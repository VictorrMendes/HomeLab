<div align="center">

# 🖥️ HomeLab — VMServer

> Um servidor caseiro self-hosted que reúne automação, inteligência artificial, armazenamento, entretenimento e monitoramento em um único ambiente.

![Status](https://img.shields.io/badge/Status-Em_Evolução-1D9E75?style=flat-square)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=flat-square&logo=ollama&logoColor=white)

</div>

---

## 💡 Sobre o projeto

Desde cedo, sempre gostei da ideia de transformar tecnologia em algo que fizesse parte do meu dia a dia — como os assistentes pessoais e as casas inteligentes dos filmes de ficção científica.

O **VMServer** nasceu quando decidi reaproveitar um notebook antigo com processador Celeron para construir meu próprio servidor. O que começou como um pequeno experimento com Linux e Docker se tornou um laboratório pessoal de infraestrutura, automação e desenvolvimento.

Hoje, o HomeLab é um ambiente onde posso estudar, hospedar minhas aplicações, experimentar tecnologias e centralizar serviços que utilizo diariamente, com maior controle sobre meus dados.

---

## 📌 O que posso fazer com o HomeLab?

| Funcionalidade | Descrição |
| --- | --- |
| 🏠 **Casa inteligente** | Controle e automação de dispositivos residenciais com Home Assistant. |
| ⚡ **Automações** | Criação de workflows, integração entre serviços e execução de tarefas recorrentes com n8n. |
| ☁️ **Nuvem pessoal** | Armazenamento, sincronização e acesso a arquivos com Nextcloud. |
| 🎬 **Central de mídia** | Acesso à biblioteca pessoal de filmes, séries e outros conteúdos com Jellyfin e Plex. |
| 🧠 **IA local** | Execução de modelos de linguagem e experimentação com aplicações de inteligência artificial através do Ollama. |
| 📊 **Monitoramento** | Acompanhamento de métricas e disponibilidade dos serviços com Grafana, Prometheus e Uptime Kuma. |
| 🔔 **Notificações** | Alertas de automações e serviços através do ntfy. |
| 🌐 **Acesso remoto** | Conexão ao ambiente privado com Tailscale e publicação de serviços selecionados por Cloudflare Tunnel. |

---

## 📸 Registros do projeto

Alguns registros da primeira versão do VMServer, quando o laboratório começou a integrar automação e inteligência artificial ao cotidiano.

<div align="center">

  <img src="./image-1.png" alt="Fluxo de automação da primeira versão do VMServer" width="95%" />

  <p><em>Automação e integração entre os serviços do laboratório.</em></p>

  <img src="./image.png" alt="Demonstração da primeira versão do VMServer" width="85%" />

  <p><em>Experiência com o assistente pessoal e os serviços integrados.</em></p>

</div>

---

## 💻 Hardware

O laboratório começou em um notebook reaproveitado e evoluiu para uma máquina com maior capacidade de processamento e armazenamento.

| Componente | Configuração |
| --- | --- |
| 💻 **Servidor** | Samsung NP550XCJ |
| ⚙️ **Processador** | Intel Core i5-10210U |
| 🧩 **Memória RAM** | Aproximadamente 14 GiB disponíveis |
| 💾 **Armazenamento** | SSD de 238 GB + HD de 1 TB |
| 🐧 **Sistema operacional** | Ubuntu Server |
| 📦 **Contêineres** | Docker e Docker Compose |

*Configuração mais recente registrada em novembro de 2026.*

---

## 🚀 Stack tecnológica

### Infraestrutura e gerenciamento

- **[Ubuntu Server](https://ubuntu.com/server)** — Sistema operacional do servidor.
- **[Docker](https://www.docker.com/)** e **Docker Compose** — Gerenciamento dos serviços em contêineres.
- **[Portainer](https://www.portainer.io/)** — Administração visual de contêineres.
- **[Heimdall](https://heimdall.site/)** — Painel de acesso aos serviços.

### Automação e inteligência artificial

- **[n8n](https://n8n.io/)** — Workflows e integrações.
- **[Home Assistant](https://www.home-assistant.io/)** — Automação residencial.
- **[Ollama](https://ollama.com/)** — Modelos de IA locais.
- **[ntfy](https://ntfy.sh/)** — Notificações.

### Monitoramento e observabilidade

- **[Grafana](https://grafana.com/)** — Visualização de métricas.
- **[Prometheus](https://prometheus.io/)** — Coleta de métricas.
- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** — Monitoramento de disponibilidade.

### Armazenamento e mídia

- **[Nextcloud](https://nextcloud.com/)** — Nuvem pessoal.
- **[Jellyfin](https://jellyfin.org/)** e **[Plex](https://www.plex.tv/)** — Biblioteca de mídia.
- **Samba** — Compartilhamento de arquivos na rede local.

### Rede e acesso

- **[Tailscale](https://tailscale.com/)** — Acesso remoto à rede privada.
- **[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)** — Exposição de serviços selecionados.

---

## 🌙 Projetos relacionados

**[Khonshu — Personal AI Operating System](https://github.com/VictorrMendes/khonshu)**

Sistema de inteligência artificial pessoal que reúne memória, conhecimento, ferramentas e automações. O HomeLab é o ambiente de experimentação e hospedagem dos meus projetos self-hosted.

---

<div align="center">

Desenvolvido por **Victor Mendes** 🚀

[GitHub](https://github.com/VictorrMendes) · [Portfólio](https://www.vmstorm.com.br) · [LinkedIn](https://www.linkedin.com/in/victor-mendes-de-souza-728270234/)

_Transformando um notebook esquecido em um universo de possibilidades._

</div>
