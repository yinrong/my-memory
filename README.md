# Encrypted Dotfiles Backup Branch (`dotfiles-enc`)

This isolated orphan branch stores only a client-side OpenSSL-encrypted archive of global AI configuration files.
No plaintext configuration or credentials are stored on this branch.

## Decrypt & Restore

```powershell
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\.bg-runner\dotfiles-cloud-sync.ps1" -Action pull
```

Or manually with OpenSSL:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 100000 -in dotfiles.tar.gz.enc -out dotfiles.tar.gz -pass file:~/.yin-dotfiles-key
tar -xzf dotfiles.tar.gz -C ~/.yin-ai-dotfiles
```