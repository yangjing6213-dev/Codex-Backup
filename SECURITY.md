# Security

Do not publish or attach personal backup repositories, restored files, or `.rehome` packages to public issues. Restoring files does not remove sensitive data.

- **Full local project backup.** Since v0.1.3, it includes readable regular files in selected projects, including `.env` files, private keys, tokens, dependencies, and Git and worktree data. Backups are stored in an encrypted restic repository. Use a strong, separate recovery password and keep it apart from the repository.
- **Codex data backup.** The Codex data folder has its own exclusions for known sign-in credentials, cookies, private keys, and `.env` files. These exclusions do not apply to full project backups.
- **ReHome migration package.** `.rehome` export uses a separate set of exclusions and is not an encrypted restic backup. It can still contain private conversation history, project files, local paths, and generated artifacts. File-only restore does not send a model request. The optional “Migrate and connect to Codex” verification, if separately authorized, uses the selected conversation's context with the configured model service even when cloud backup is off.

For details, see the [English user guide](docs/USER_GUIDE.en.md) or [中文使用指南](docs/USER_GUIDE.zh-CN.md).

If you discover an unintended inclusion path or security issue, report it privately to the repository owner.
