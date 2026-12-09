llama-cpp-python-wheels

Este repositorio contiene wheels precompilados de llama-cpp-python para Windows x64 con Python 3.13.  
La idea es simple: evitar la compilación manual y permitir una instalación rápida.

Wheel disponible
- llama_cpp_python-0.3.20-py3-none-win_amd64.whl
  - OS: Windows 10/11 (64 bits)
  - Python: 3.13.x
  - Arquitectura: CPU-only
  - Tamaño: ~7.5 MB

Instalación
Descarga el archivo `.whl` desde la sección Releases y luego instala con:

Powershell
py -3.13 -m pip install llama_cpp_python-0.3.20-py3-none-win_amd64.whl

## Dependabot

- **Configuración:** [`.github/dependabot.yml`](.github/dependabot.yml)
- **Alerts / updates:** [Dependabot](https://github.com/daos209/llama-cpp-python-wheels/security/dependabot)

Las actualizaciones y correcciones de seguridad se revisan en PRs; **no hay merge automático**.
