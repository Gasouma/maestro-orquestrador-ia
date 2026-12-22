---
description: Abre o painel visual do Maestro, se estiver instalado
---

Abra o painel visual do Maestro (app opcional). Responda em pt-BR, curto.

1. No Windows, rode com a ferramenta Bash ou PowerShell, um comando simples:
   `powershell -NoProfile -Command "if (Test-Path \"$env:LOCALAPPDATA\Programs\Maestro\Maestro.exe\") { Start-Process \"$env:LOCALAPPDATA\Programs\Maestro\Maestro.exe\"; 'ABRIU' } elseif (Get-Command Maestro.exe -ErrorAction SilentlyContinue) { Start-Process Maestro.exe; 'ABRIU' } else { 'NAO' }"`
2. Se a saída for `ABRIU`, diga que o painel foi aberto.
3. Se for `NAO` (ou o sistema não for Windows), explique que o painel é opcional e não está instalado: tudo funciona por comandos (/maestro:orquestrar e /maestro:projeto). Não tente instalar nada.
