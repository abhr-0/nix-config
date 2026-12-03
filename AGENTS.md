# AGENTS.md

Flake-based NixOS + Home Manager config for hosts `earth` and `pluto` (x86_64-linux).
`README.md` has the host/directory overview. Modules are loaded with `import-tree`;
there is no central import list.

## Commands

| Purpose                                                       | Command                                                                                             |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| CI gate (nixvim + pre-commit; hosts are shallow-checked)      | `nix flake check`                                                                                   |
| Cheap eval of one host                                        | `nix eval --raw .#nixosConfigurations.earth.config.system.build.toplevel.drvPath`                   |
| List a host's effective feature flags                         | `nix eval .#nixosConfigurations.earth.config.systemSettings`                                        |
| Build host without switching                                  | `nixos-rebuild build --flake .#earth`                                                               |
| Apply host                                                    | `sudo nixos-rebuild switch --flake .#earth` (or `nh os switch`; `nh` is preconfigured to this repo) |
| Build VM variant                                              | `nixos-rebuild build-vm --flake .#earth` (or `nh os build-vm`)                                      |
| Run nixvim config                                             | `nix run .#neovim`                                                                                  |
| Check nixvim only                                             | `nix build .#checks.x86_64-linux.neovim`                                                            |
| Dev shell (sops, age, nix-init, nurl, nix-update, pre-commit) | `nix develop` (or `direnv allow`)                                                                   |
| Format / lint                                                 | `nix fmt`; `pre-commit run --all-files`                                                             |

There is no separate test suite; `nix flake check` is the verification step. For hosts it is
shallow: it only forces `config.system.build.toplevel` far enough to check it is a
derivation and to run assertions, but never instantiates it. Evaluation warnings (e.g.
renamed Home Manager options) and deep errors only surface from the cheap-eval command
above or an actual build, so run that when touching host or HM modules.
Home Manager is a NixOS module by default here, so `home-manager switch` does not apply
this config; rebuild the host instead. A host that sets
`systemSettings.home-manager.enable = false` and carries `hosts/<hostName>/home.nix`
is switched standalone with `home-manager switch --flake .#abhro@<hostName>` (opt in by
renaming `modules/flake-parts/_home-manager.nix`).

## Module layout

- `modules/flake-parts/*.nix` are flake-parts modules: they build the flake outputs and
  are the root of the import chain (flake-parts → nixos → home-manager, and
  flake-parts → nixvim). `modules/flake-parts/nixos.nix` scans `hosts/` and creates
  `nixosConfigurations.<hostName>` from `hosts/<hostName>/configuration.nix`; a new host
  directory is enough. A directory may instead (or additionally) hold
  `hosts/<hostName>/home.nix`, the machine's standalone Home Manager entrypoint
  (`homeConfigurations."<username>@<hostName>"`); both files together mean standalone HM
  on a NixOS host.
- `modules/nixos/**` is auto-imported into every host. `common/` is unconditional;
  `features/*.nix` expose `systemSettings.<name>.enable` (or `.bootloader`) that each
  host toggles in `hosts/<hostName>/configuration.nix`. `features/home-manager.nix` owns
  the HM NixOS-module import and settings and declares
  `systemSettings.home-manager.enable`.
- `modules/nixos/users/*.nix` holds per-user configuration: the account, its password
  source, the Home Manager attach point (`home-manager.users.<name>`, gated on
  `systemSettings.home-manager.enable`), and the AccountsService avatar service, which
  is gated on `services.displayManager.enable`.
- Hosts list only what differs from the default: `mkEnableOption` defaults to `false`,
  so both hosts enable `home-manager` explicitly; `secrets` is defaulted on by the user
  module (abhro's password comes from sops), and `bootloader` has no default so every host
  must choose one. Print the effective set with
  `nix eval .#nixosConfigurations.<hostName>.config.systemSettings`.
- `modules/home-manager/*.nix` is auto-imported as part of the NixOS HM module
  (`useGlobalPkgs = true`) and also as the base of every standalone HM host; the shared
  entrypoint is `default.nix`. There is one user (`abhro`), so there is no per-user
  directory level; adding a user means a subdirectory here plus an entry-point edit.
  Use the passed `pkgs`; don't instantiate another nixpkgs.
- `import-tree` ignores any path containing a `_`-prefixed component. Disabled modules
  are deliberately kept as `_home-manager.nix` (the standalone-HM flake entrypoint),
  `_sops.nix`, `_winrdp.nix`; rename to activate them. They are never evaluated, so CI
  does not check them.
- `modules/nixvim/**` is standalone: `modules/flake-parts/nixvim.nix` evaluates it with
  `evalNixvim` against the host `nixpkgs`, and
  exposes it as `packages.neovim` (`nix run .#neovim`). `modules/flake-parts/pkgs.nix`
  also exposes all `perSystem` packages as `localPkgs`, so HM installs that same build via
  `localPkgs.neovim` in `modules/home-manager/default.nix` (package and `$EDITOR`).
  Nixvim breakage therefore still surfaces in `nix flake check` and host rebuilds.
  Put language/filetype config in `modules/nixvim/langs/`, plugin config in
  `modules/nixvim/plugins/`.

## Packages and overlays

- To add a local package, create `pkgs/<name>.nix` as a `callPackage`-style function.
  `modules/flake-parts/pkgs.nix` auto-loads every file in `pkgs/` as `localPkgs.<name>` and
  `packages.<system>.<name>`. Reference it as `localPkgs.foo` in modules.
- The devshell provides package-maintenance tools: `nix-init` scaffolds a derivation
  from a source URL, `nurl` generates fetcher calls with hashes, and `nix-update`
  bumps the version/hash of an existing package.
- `unstablePkgs` is a separate nixpkgs-unstable instance exposed by the same overlay. It
  is currently unused (nothing is inherited from it), so system packages come from 26.11;
  reach for `unstablePkgs.<pkg>` when the stable version is too old.
- nixvim is pinned to its `nixos-26.11` branch in `flake.nix` and follows `nixpkgs`. If it
  fails to build, remove the follow in both `flake.nix` and
  `modules/flake-parts/nixvim.nix` (per the warning in those files).

## Repo-specific gotchas

- `hosts/*/hardware-configuration.nix` is generated by `nixos-generate-config`;
  pre-commit and statix ignore it. Don't hand-edit it.
- Standalone HM hosts reuse the whole `modules/home-manager` tree, which is
  GNOME/dconf/flatpak-flavoured; a non-Linux host would need `lib.mkIf pkgs.stdenv.isLinux`
  guards or `disabledModules`. Don't run `home-manager switch` and the NixOS HM module on
  the same host: disable `systemSettings.home-manager.enable` first, since both write
  `~/.config` and own the HM generation.
- `.pre-commit-config.yaml` is generated by git-hooks.nix and gitignored. Edit hooks in
  `modules/flake-parts/shell.nix`; never edit the generated file.
- Secrets use sops-nix + age; `secrets/*.yaml` are encrypted. `secrets/host.yaml` is the
  default; `modules/nixos/features/usbguard.nix` defaults
  `systemSettings.usbguard.sopsFile` to `secrets/<host>.yaml` and feeds it to
  `usbguard_rules_file`. Feature modules anchor secret paths as
  `inputs.self + "/secrets/…"` so they survive moving the module tree.
  Add host keys/rules in `.sops.yaml` when adding a host or secret. `age.sshKeyPaths = []`
  and `generateKey = false`, so sops-nix will not import or generate host keys.
- NixOS `system.stateVersion` is `23.05` and HM is `24.11`; don't bump without intent.
- `nixpkgs` is pinned to 26.11 and nixvim to its matching `nixos-26.11` branch;
  `nixpkgs-unstable` still exists but is currently unused. Don't assume a package
  version matches upstream.
