# Contributing to Kryvanta

Thank you for contributing to Kryvanta projects.

## Reporting Bugs

Use the **Bug report** form in the target repository (`Issues > New issue > Bug report`) and include your device model, OS version, app version, reproduction steps, and any crash log or logcat output.

## Pull Requests

1. Keep each pull request focused on a single bug fix or feature.
2. Follow Conventional Commits for commit messages (for example: `feat(ui): ...`, `fix(input): ...`, `docs(readme): ...`).
3. Verify your changes build and pass checks locally before opening a PR.

## Local Verification

| Repository | Verification commands |
| --- | --- |
| `iDesk` | `xcodegen && scripts/build-ipa.sh` |
| `Olyvexis` | `./gradlew assembleDebug lintDebug` |
| `Mirrovex` | `cargo fmt --all --check && cargo clippy --workspace --all-targets && cargo test --workspace` |
| `Trilith` | `./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintDebug` |

## License

All Kryvanta repositories are licensed under **AGPL-3.0**. By contributing, you agree that your contributions are licensed under the same terms.
