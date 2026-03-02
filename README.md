# 🐧 Instalação do Debian no WSL 2

Guia prático para configurar um ambiente Linux estável no Windows 10/11.

## 🛠️ Requisitos de Hardware
* **Virtualização:** Deve estar ativada na BIOS (VT-x ou AMD-V).
* **WSL 2:** Garante performance superior usando um kernel Linux real.

## 🚀 Passo a Passo
1. Abra o PowerShell (Adm) e rode: `wsl --install -d Debian`.
2. Reinicie o computador.
3. Defina seu usuário e senha no terminal que abrirá.
4. Atualize o sistema: `sudo apt update && sudo apt upgrade -y`.

## 📊 Comandos de Monitoramento
* Verificar specs do processador no Linux: `lscpu`
* Verificar uso de memória: `free -h`
