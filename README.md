# Guia de Simulação de Ataque de Força Bruta com Medusa no Metasploitable 2

## 📋 Índice
1. [Pré-requisitos](#pré-requisitos)
2. [Configuração do Ambiente](#configuração-do-ambiente)
3. [Verificação de Serviços Ativos](#verificação-de-serviços-ativos)
4. [Preparação das Listas](#preparação-das-listas)
5. [Execução dos Ataques](#execução-dos-ataques)
6. [Análise dos Resultados](#análise-dos-resultados)
7. [Considerações Finais](#considerações-finais)

---

## 🎯 Objetivo

Simular um ataque de força bruta contra o Metasploitable 2 utilizando a ferramenta Medusa, testando múltiplos serviços (SSH, FTP, Telnet, PostgreSQL) para identificar credenciais fracas ou padrão.

---

## 1. Pré-requisitos

### Hardware/Software Necessário
- **Máquina Atacante**: Kali Linux (ou qualquer distro com Medusa instalado)
- **Máquina Alvo**: Metasploitable 2
- **Hypervisor**: VirtualBox ou VMware
- **Rede Isolada**: Host-Only ou Rede Interna

### Instalação do Medusa (se necessário)
```bash
# No Kali Linux, o Medusa geralmente já está instalado
sudo apt update
sudo apt install medusa

# Verificar instalação
medusa -h