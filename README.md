# signature-monitor

Pattern offsets and IPC specs extracted from Valve's `steamclient64.dll` and `SteamUI.dll` builds, indexed by binary SHA-256.

## Files

- `index.json`: list of published pattern and IPC files with entry counts
- `pattern/steamclient/<sha256>.toml`: relocated `.text` RVAs for `steamclient64.dll`
- `pattern/steamui/<sha256>.toml`: relocated `.text` RVAs for `SteamUI.dll`
- `ipc/steamclient/<sha256>.toml`: `IClientUser` and `IClientUtils` vtable slots and IPC call IDs
- `seeds/`: signature definitions used when a new client build ships
