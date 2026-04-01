# fnwinget

Automatically version-controls installed Windows packages via `winget export`.

## How it works

A Windows Task Scheduler task triggers on MsiInstaller event 1033 (any app install). It runs `update-winget.ps1`, which:

1. Clones/pulls the `winget` branch of this repo into a temp directory
2. Runs `winget export` to snapshot all installed packages
3. Strips the `CreationDate` field (so unchanged installs don't create noise commits)
4. Commits and pushes

## Setup

1. Grant your user "Log on as batch job" rights:
   - Open `secpol.msc` → Security Settings → Local Policies → User Rights Assignment → Log on as batch job
2. Import the scheduled task:
   ```powershell
   Register-ScheduledTask -Xml (Get-Content "Maintain Winget Batch.xml" -Raw) -TaskName "Rhombus\fnwinget"
   ```
3. Create the `winget` branch on the remote:
   ```bash
   git checkout --orphan winget
   git rm -rf .
   git commit --allow-empty -m "init winget branch"
   git push -u origin winget
   ```

## Manual run

```powershell
.\update-winget.ps1 -RepoUrl git@github.com:fnrhombus/fnwinget.git
```

## License

THE BEER-WARE LICENSE (Revision 42)
