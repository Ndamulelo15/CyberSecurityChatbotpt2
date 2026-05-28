## Documentation
- [x] Update `README.md` to remove merge-conflict markers and reflect the WPF app.
- [x] Update workflow instructions in `README.md`.
- [x] Add `WORKFLOW.md` with CI workflow explanation.

## GitHub Actions
- [x] Create/update `.github/workflows/dotnet.yml` for WPF CI.
- [x] Ensure workflow uses `windows-latest`.
- [x] Ensure workflow uses `.NET 10.0.x`.
- [x] Remove/avoid `dotnet test` step (no test projects).

## Validation
- [ ] Run `dotnet build -c Release` and `dotnet publish -c Release` locally and verify no build errors.
- [ ] (Optional) Verify GitHub Actions runs and produces a `CyberSecurityChatbot-WPF` artifact.

