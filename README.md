# Dotfiles

Welcome to my dotfiles repository. This repo contains my personal configuration
files and scripts to set up and maintain a consistent, productive workstation
environment. It leverages modern tools to securely manage, encrypt, and apply
these configurations.

## Core Tools

- **chezmoi**: My primary dotfile manager, allowing me to easily manage and
  deploy configurations across multiple machines with minimal effort. It also
  supports templating, encryption, and multiple operating systems. Learn more at
  [https://chezmoi.io/](https://chezmoi.io/).

- **age**: Used to encrypt sensitive configuration files within the dotfiles to
  keep secrets safe. Age is a simple, modern, and secure encryption tool. More
  info at [https://age-encryption.org/](https://age-encryption.org/).

## Shell & Environment Tools

- **fish shell**: My preferred interactive shell for its user-friendly and
  powerful features, including syntax highlighting, autosuggestions, and
  scripting capabilities. Configured here to enhance productivity. Visit
  [https://fishshell.com/](https://fishshell.com/).

- **starship**: A cross-shell prompt used here to provide a fast, customizable,
  and minimal prompt that works across all my shells with consistent theming and
  useful information. More details at
  [https://starship.rs/](https://starship.rs/).

- **zsh** and **oh-my-zsh**: zsh as an alternative shell with oh-my-zsh to
  manage its configuration and plugins. Useful for specific use cases or
  preferences. Oh-my-zsh can be found at [https://ohmyz.sh/](https://ohmyz.sh/).

Other Tools Mentioned:

- **ssh**: For secure remote access and key management, integrated into my
  workflow and configuration.

- **Kubernetes** and **Helm**: Used for managing container orchestration and
  package management in Kubernetes environments.

- **Talos**: Utilized for secure Kubernetes cluster bootstrapping and
  management.

## Clone & Initialize

Install chezmoi using one of the recommended methods on their website at
[https://www.chezmoi.io/install/](https://www.chezmoi.io/install/).

For a first time user, follow the
[quick start](https://www.chezmoi.io/quick-start/) guide to get started.

To clone and initialize this dotfiles repository on a new workstation, follow
these steps:

```bash
export GITHUB_USERNAME=barstown
chezmoi init --apply $GITHUB_USERNAME
```

If you have encrypted files managed by age, make sure your age private key is
available in the environment or specified for decryption.

## Rotating the age Key

All `encrypted_*` files are encrypted to a single age recipient, set in
`.chezmoi.toml.tmpl`. The matching private key lives at
`~/.config/chezmoi/key.txt` and is stored in this repo as `key.txt.age`,
protected by a passphrase. `run_onchange_before_decrypt-private-key.sh.tmpl`
decrypts it on a fresh machine.

Rotating the key means re-encrypting every file, replacing `key.txt.age`, and
then updating each machine. Do the steps in order: a machine with the old key
cannot decrypt files encrypted to the new one.

> [!NOTE]
> Re-encrypting does not change older commits, which still hold copies
> encrypted to the old key. If the old key may have leaked, also rotate the
> secrets themselves (SSH keys, tunnel credentials, kubeconfig, vault
> passwords).

### Requirements

- age v1.3.0 or newer for post-quantum keys (`age-keygen -pq`).
- chezmoi is configured with `useBuiltin = false`, so it runs the external
  `age` binary. If a machine uses chezmoi's built-in age instead, check that its
  chezmoi version supports the key type.
- `chezmoi age encrypt` only supports passphrases. Use `chezmoi encrypt` and
  `chezmoi decrypt` for recipient-based encryption.

### 1. Re-encrypt on the main machine

Work in the chezmoi source directory (`chezmoi cd`), starting from a clean,
up-to-date `main`.

```bash
# Back up the old key; keep it until every machine is migrated
cp ~/.config/chezmoi/key.txt ~/key-old-backup.txt

# Generate the new key next to the old one (don't replace it yet)
age-keygen -pq -o ~/.config/chezmoi/key-new.txt
NEW=$(age-keygen -y ~/.config/chezmoi/key-new.txt)

# Re-encrypt every file: decrypt with the old key, encrypt to the new one
for f in $(git ls-files '*encrypted_*'); do
  chezmoi decrypt "$f" | age -a -r "$NEW" > "$f.new" && mv "$f.new" "$f"
done

# Replace the passphrase-protected copy of the key
age -p -a -o key.txt.age ~/.config/chezmoi/key-new.txt
```

Set `recipient` in `.chezmoi.toml.tmpl` to the value of `$NEW`, then switch
over and check:

```bash
mv ~/.config/chezmoi/key-new.txt ~/.config/chezmoi/key.txt
chezmoi init     # regenerates chezmoi.toml with the new recipient
chezmoi diff     # should be empty apart from the usual .zwc noise

# Confirm the passphrase copy matches the active key
cmp <(age -d key.txt.age) ~/.config/chezmoi/key.txt && echo OK
```

An empty diff shows that every file decrypts with the new key to exactly what is
already on disk. Commit and push.

### 2. Update every other machine

Don't run `chezmoi update` or `chezmoi apply` until the last step: until then
the machine still has the old key and can't decrypt the new files.

```bash
# 1. Check age is new enough for the key type
age --version

# 2. Pull without applying
chezmoi git status
chezmoi git -- pull --ff-only

# 3. Back up the old key, then decrypt the new one
#    (a separate file keeps a passphrase typo from breaking key.txt)
cp ~/.config/chezmoi/key.txt ~/key-old-backup.txt
chezmoi age decrypt --passphrase "$(chezmoi source-path)/key.txt.age" \
  -o ~/.config/chezmoi/key-new.txt
chmod 600 ~/.config/chezmoi/key-new.txt
mv ~/.config/chezmoi/key-new.txt ~/.config/chezmoi/key.txt

# 4. Regenerate the config (saved prompt answers are reused)
chezmoi init

# 5. Check, then apply
chezmoi diff
chezmoi apply
```

If `chezmoi diff` shows changes to secret files, stop and investigate before
applying: that machine's copies have drifted from the repo.

To back out partway through, restore `~/key-old-backup.txt` as `key.txt` and
run `chezmoi git -- reset --hard ORIG_HEAD` to undo the pull.

### 3. Clean up

Once every machine is migrated, delete `~/key-old-backup.txt` on each of them.

## Additional Notes

- This setup is designed to be minimal, portable, and easy to update.
- Encryption with age is set up following chezmoi's documentation at
  [https://www.chezmoi.io/user-guide/frequently-asked-questions/encryption/](https://www.chezmoi.io/user-guide/frequently-asked-questions/encryption/).

Feel free to explore the repository and customize as needed for your own
workflow.
