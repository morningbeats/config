Checkpoint-Computer `
  -Description "Fresh Windows Install" `
  -RestorePointType "MODIFY_SETTINGS"

Rename-Computer -NewName "DESKTOP-NAMEGOESHERE" -Force
Set-TimeZone -Id "Eastern Standard Time"

irm "https://christitus.com/win" | iex

& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))
