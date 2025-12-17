# 🦅 HAWK-SEC-LAB: Mini SOC com Wazuh (On-Prem + AWS Logs)

![Status](https://img.shields.io/badge/Status-Monitoramento_Ativo-success?style=for-the-badge&logo=statuspage)
![Wazuh](https://img.shields.io/badge/Core-Wazuh_SIEM%2FXDR-blueviolet?style=for-the-badge&logo=wazuh)
![Docker](https://img.shields.io/badge/Infra-Docker_Containers-2496ED?style=for-the-badge&logo=docker)

> **Visão do Projeto:** transformar um homelab em um mini **Security Operations Center (SOC)** com arquitetura clara, telemetria real (**Windows + Linux**) e validação operacional — com evolução planejada para cenário híbrido (AWS).

---

## ✅ O que este projeto demonstra (sem teatro)

- **SOC Core** centralizado em hardware dedicado (**Xeon / Ubuntu / Docker**)
- **Telemetria real** de endpoints (**Windows + 2 Linux**: Mini PC + VM Kali com agente)
- **Ingestão** via **TCP 1514** e acesso do analista via **HTTPS 443**
- **Emulação controlada de adversário** (Kali VM → Target) para gerar eventos e validar detecções
- **Reprodutibilidade**: deploy e validação com comandos objetivos

---

## 🧱 1) Blueprint de Arquitetura (Hub-and-Spoke)

O diagrama abaixo resume os fluxos principais:
- **Logs/telemetria** dos agentes entrando no SOC Core via **TCP 1514**
- **Acesso do analista** ao Wazuh Dashboard via **HTTPS 443**
- **Ataque controlado** (Kali VM) gerando eventos para validar detecções

<img width="1672" height="934" alt="diagrama-arquitetura-homelab" src="https://github.com/user-attachments/assets/982e9edc-70f8-467c-b545-f7dc69b88c04" />


---

## 📊 2) Visão de Agents (telemetria viva)

Este painel mostra os agentes atuais do homelab, quais sistemas operacionais estão enviando e como estão agrupados (Windows e Linux).

<img width="2555" height="1174" alt="dashboard-agents- wazuh" src="https://github.com/user-attachments/assets/7549a9ba-2411-4a93-a3d1-859eb7210973" />



## ☁️ 2.1) Roadmap híbrido (AWS — logs na nuvem)
Além do on-prem, eu já tenho CloudTrail + S3 + GuardDuty rodando e o próximo passo é ingestão no Wazuh para trazer visibilidade de nuvem pro mesmo SOC: os logs de auditoria ficam centralizados e guardados no S3 (retenção/histórico), e os eventos de segurança como CloudTrail e GuardDuty entram no fluxo de monitoramento para correlação junto com o que acontece nos endpoints.

A ideia é evoluir pra um cenário híbrido de verdade, onde eu também consigo enxergar o que acontece na nuvem com o mesmo nível de clareza que eu tenho nos endpoints.

- **Centralizar auditoria com CloudTrail** (quem fez o quê, quando e de onde)
- **Guardar logs em S3** (retenção, histórico e evidência — sem depender só do console)
- **Adicionar camadas de detecção** (ex.: GuardDuty) para ter sinal de ameaça pronto pra correlação

O objetivo no curto prazo é **coletar e armazenar direito**. No médio prazo, é **puxar esses logs pro SOC** e correlacionar com o que acontece no meu ambiente on-prem (mesmo fluxo, mesma mentalidade de investigação).

<img width="2555" height="1233" alt="aws-logs" src="https://github.com/user-attachments/assets/430ee07a-e85a-4974-bb87-53cef906dcc3" />




---

## 🖥️ 3) Infraestrutura Física e Virtual

### 3.1 SOC Core (Servidor Xeon)
- **Hardware:** Intel Xeon Kit + RX 580 + **8 GB RAM**
- **SO:** Ubuntu Server
- **Papel:** host do Docker onde rodam Wazuh Manager, Indexer e Dashboard (**núcleo do SOC**)

![hardware-xeon](https://github.com/user-attachments/assets/d2b7743e-00d1-4e0f-971f-345e10cc4ede)

### 3.2 Workstation do Analista (Ryzen / Windows 11)
- **Hardware:** Ryzen 7 5700X + **32 GB RAM** + **RTX 4060**
- **SO:** Windows 11
- **Papel:** console principal do analista **+ endpoint monitorado** (**Sysmon + Wazuh Agent**)

![workstation-ryzen](https://github.com/user-attachments/assets/9a45d0f0-21d8-4581-9907-d3967045e85b)

### 3.3 Mini PC N3350 (Ubuntu) — Probe/Target

O Mini PC é o componente que dá realismo ao lab: um endpoint com baixo recurso, operando como Probe/Target.

simula um dispositivo de filial/IoT sob restrição de CPU e RAM  
valida estabilidade de ingestão para o SOC  
serve como alvo controlado para scans ou bruteforce vindos da VM Kali que será usada para geração de eventos  

![hardware-mini-pc](https://github.com/user-attachments/assets/72bcd525-c3ff-49d4-84f5-f72402062c5d)

### 3.4 VM do Atacante (Kali Linux)
- **Software:** Kali Linux (VirtualBox)
- **Papel:** emulação de adversário para gerar atividade controlada (scans / brute-force) e validar detecção no SOC

![vm-kali](https://github.com/user-attachments/assets/32e1be2b-34d7-4997-8189-c2d68e850870)



### 3.5 Gateway de Borda (Roteador Xiaomi AX3000)

O Xiaomi AX3000 é o ponto de entrada e saída do lab. Ele atua como gateway de borda, fornecendo NAT e conectividade (Wi-Fi/cabeado) para os dispositivos, e funciona como a primeira camada de separação entre a rede do homelab e o resto do ambiente.

<img width="3368" height="4428" alt="Roteador Xiaomi AX3000" src="https://github.com/user-attachments/assets/a8b0357b-892a-4e79-9cc6-8f0dab6326cc" />


---

## 🧩 4) Stack (o que roda onde)

| Componente | Onde | Função |
| :--- | :--- | :--- |
| **Gateway** | Xiaomi AX3000 | Borda da rede (NAT / Wi-Fi) |
| **Wazuh Manager** | Xeon (Docker) | Ingestão, parsing e correlação inicial de eventos |
| **Wazuh Indexer** | Xeon (Docker) | Armazenamento e busca dos eventos |
| **Wazuh Dashboard** | Xeon (Docker) | Visualização e investigação |
| **Wazuh Agent (Windows)** | Workstation Ryzen (Windows 11) | Coleta e envio de telemetria do endpoint |
| **Wazuh Agent (Linux)** | Mini PC N3350 (Ubuntu) | Telemetria de endpoint low-resource (Probe/Target) |
| **Wazuh Agent (Linux)** | Kali VM (VirtualBox) | Telemetria gerada por emulação/atividade controlada |
| **Kali VM** | VirtualBox (na Workstation) | Emulação controlada de adversário |

---

## 🔁 5) Interação entre as ferramentas (direto ao ponto)

- Agentes (endpoints) enviam eventos para o **Wazuh Manager** via **TCP 1514**
- O **Wazuh Manager** processa e encaminha os eventos para o **Wazuh Indexer**
- O **Wazuh Dashboard** consulta o Indexer para visualização e investigação
- O Analista acessa o Dashboard via **HTTPS 443**

**Resumo:** `Agents → Manager → Indexer ← Dashboard`

> “Enterprise em 4 linhas”: **Manager** ingere e correlaciona → **Indexer** guarda e indexa → **Dashboard** consulta e exibe → **Analista** investiga e valida.

---

## 🔒 6) Portas e Fluxos (referência rápida)

- **TCP 1514** — ingestão de telemetria (**Agents → Manager**)
- **HTTPS 443** — acesso do analista (**Workstation → Dashboard**)
- **9200** — API do Indexer (diagnóstico/saúde do serviço, quando necessário)

> Observação: portas podem variar conforme versão do compose / reverse proxy, mas o **fluxo lógico** permanece.

---

## 📦 7) Deploy + Validação (COPIAR E COLAR)

Como usar: execute o bloco **SOC CORE (XEON)** no servidor Xeon e o bloco **ENDPOINTS (MINI PC / WINDOWS / KALI)** nos endpoints.
Ajuste `<IP_DO_XEON>` quando necessário.
...
# ============================================================

```bash

...
# ============================================================

# ============================================================
# HAWK-SEC-LAB — DEPLOY + VALIDAÇÃO (COPIAR E COLAR)
# ============================================================

# ============================================================
# SOC CORE (XEON) — DEPLOY DO STACK (WAZUH DOCKER)
# ============================================================

# 1) Clonar repositório oficial (single-node)
git clone -b v4.7.2 https://github.com/wazuh/wazuh-docker.git

# 2) Entrar no diretório (pode variar conforme a versão)
cd wazuh-docker/single-node

# 3) Gerar certificados do indexer
docker-compose -f generate-indexer-certs.yml run --rm generator

# 4) Subir o stack
docker-compose up -d


# ============================================================
# SOC CORE (XEON) — VALIDAÇÃO DE SERVIÇOS (SEM PRINT)
# ============================================================

# A) Verificar containers em execução
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# B) Confirmar porta 1514 ouvindo (ingestão)
sudo ss -lntp | grep ":1514" || true

# C) Confirmar porta 443 disponível (acesso ao dashboard)
sudo ss -lntp | grep ":443" || true

# D) Logs recentes do Manager (últimos eventos do container)
docker logs --tail 80 wazuh-manager 2>/dev/null || true


# ============================================================
# ENDPOINT (MINI PC - UBUNTU) — VALIDAÇÃO DO AGENTE (SEM PRINT)
# ============================================================

# A) Status do serviço do agente
sudo systemctl status wazuh-agent --no-pager

# B) Logs recentes do agente (30 min)
sudo journalctl -u wazuh-agent --since "30 min ago" --no-pager | tail -n 40

# C) Confirmar conexão/fluxo (pode aparecer como established dependendo do modo)
sudo ss -ntp | grep ":1514" || true

# D) Teste de conectividade para a porta 1514 no Xeon
# (se falhar por falta do nc, instale: sudo apt-get install -y netcat-openbsd)
nc -vz <IP_DO_XEON> 1514


# ============================================================
# ENDPOINT (WINDOWS 11 - WORKSTATION) — CHECAGENS RÁPIDAS
# ============================================================

# PowerShell (Admin):
# Ver status do serviço do agente (nome pode variar)
Get-Service *wazuh* | Format-Table -AutoSize

# Testar conectividade com o SOC Core (TCP 1514)
Test-NetConnection <IP_DO_XEON> -Port 1514


# ============================================================
# ENDPOINT (KALI VM) — VALIDAÇÃO DO AGENTE + GERAÇÃO DE EVENTO
# ============================================================

# A) Status do agente (se instalado como serviço)
sudo systemctl status wazuh-agent --no-pager || true

# B) Logs do agente (últimos 30 min)
sudo journalctl -u wazuh-agent --since "30 min ago" --no-pager | tail -n 40 || true

# C) Gerar atividade controlada (exemplo: scan rápido no alvo)
# (Ajuste o IP do target conforme seu lab)
sudo nmap -sS -T3 -Pn <IP_DO_TARGET>


# ============================================================
# REFERÊNCIA — PORTAS E FLUXOS (MEMO)
# ============================================================
# TCP 1514  -> Agents (Mini PC/Workstation/Kali) -> Wazuh Manager (Xeon)
# HTTPS 443 -> Workstation -> Wazuh Dashboard (Xeon)
# 9200      -> Indexer API (diagnóstico)
# ============================================================
