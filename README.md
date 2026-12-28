# UpX Drive — Distribuição Pública de Releases

Este repositório contém **exclusivamente os executáveis oficiais compilados**, `SHA256SUMS.txt` e atestados de **GitHub Build Provenance** do **UpX Drive** (Windows 64 bits).

- **Instalador (NSIS):** https://github.com/feraimentor/upx-drive-releases/releases/latest/download/UpX-Drive-Instalador.exe
- **Versão Portátil:** https://github.com/feraimentor/upx-drive-releases/releases/latest/download/UpX-Drive-Portatil.exe
- **Somas SHA-256:** https://github.com/feraimentor/upx-drive-releases/releases/latest/download/SHA256SUMS.txt
- **Site Oficial:** https://upx-drive.pages.dev
- **Canal Oficial:** https://www.youtube.com/@FeraiUpX

## Verificação de Integridade (PowerShell)

```powershell
Get-FileHash .\UpX-Drive-Instalador.exe -Algorithm SHA256
```