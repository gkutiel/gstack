# Secrets

- Secret files are committed **encrypted with age** in `secrets/`, managed only by `scripts/secrets.ts`
  (`init | save | check | restore`), using the `age-encryption` package.
- `secrets/key.age` is the private key encrypted with a passphrase, `secrets/recipient.txt` the public key. The plain key
  stays in `~/.config/<slug>/age.txt`.
- `restore` never overwrites a file. `save` refuses a recipient that does not match the local key. Files are created
  readable only by the owner.
- The **developer** runs `init` in their own terminal. Have them confirm the passphrase is stored somewhere that survives
  the computer.
- After any secret changes: `save`, then commit.
- A new secret goes in `.env`, in `scripts/secrets.ts` if it is a new file, in `app.yml`, and in `docs/secrets.md`.

`docs/secrets.md` lists every secret file and what it holds, the commands, how to restore on a new computer, and **how to
replace a leaked secret** at each service (old versions stay in git history, so replace the secret itself).

Check: a round trip test, and `bun scripts/secrets.ts check`.
