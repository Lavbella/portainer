# Docker Management Dashboard: Portainer CE

---

## 🌍 Language / Idioma
* [Português (#-português)](#-português)
* [English (#-english)](#-english)

---

## 🇵🇹 Português

Este repositório fornece a configuração para implementar o **Portainer Community Edition (CE)** através do Docker Compose. O Portainer é uma interface gráfica web (GUI) poderosa que simplifica a gestão de ambientes Docker, permitindo monitorizar contentores, imagens, volumes e redes sem necessidade de recorrer à linha de comandos.

É a ferramenta ideal para centralizar e acompanhar em tempo real o estado de todos os seus projetos (como os ambientes de Streaming RTMP, IA RAG e IA Médica).

### Componentes & Portas de Rede
* **Interface Web Segura (HTTPS):** `9443` (Porta principal para aceder ao painel gráfico).
* **Porta de Túnel de Agente / HTTP:** `8000` (Utilizada para comunicações internas e ligações remotas).
* **Volume Persistente (`portainer_data`):** Mapeado no Compose para garantir que os utilizadores criados, palavras-passe e definições não se perdem.

### Pré-requisitos
* [Docker e Docker Compose](https://docker.com) instalados e em execução.
* [Git](https://git-scm.com) para clonar o projeto.

---

## Como Executar o Projeto (Passo a Passo)

### 1. Clonar (Pull) o Repositório
Abra o seu terminal na diretoria onde deseja guardar o painel e execute:
```bash
git clone https://github.com/Lavbella/portainer
cd portainer
```

### 2. Iniciar o Painel via Docker Compose
No terminal da pasta onde se encontra o ficheiro `docker-compose.yml`, execute o comando para construir e subir o ambiente de forma limpa e automatizada:
```bash
# Garantir a recriação limpa e o arranque em segundo plano
docker compose down -v
docker compose up -d --build
```
*O Docker Compose criará o volume `portainer_data` automaticamente caso este ainda não exista.*

### 3. Primeiro Acesso e Configuração
1. Abra o seu navegador de internet e aceda ao endereço:
   * **URL:** [https://localhost:9443](https://localhost:9443)
2. **Aviso de Segurança:** O navegador exibirá um aviso de certificado SSL autoassinado. Clique em **"Avançado"** e selecione **"Continuar para localhost (inseguro)"**.
3. **Criar Utilizador:** Defina um nome de utilizador (padrão: `admin`) e crie uma palavra-passe forte (mínimo de 12 caracteres).
4. **Ligar ao Docker:** Clique no botão **"Get Started"** para inicializar a ligação automática com o ambiente Docker local da sua máquina.

---

## 📊 Funcionalidades Úteis para os seus Projetos

* **Acompanhamento de Logs:** Clique no ícone de documento ao lado do contentor do Streamlit ou Nginx para ler os logs do sistema em tempo real diretamente no browser.
* **Limpeza Automática (Prune):** Remova imagens antigas da Gemma 3 ou volumes duplicados do ChromaDB acumulados durante os testes com apenas um clique na secção *Images* ou *Volumes*.
* **Estatísticas de Hardware:** Monitorize o consumo exato de CPU e Memória RAM que os seus robôs de RPA ou modelos de IA locais estão a exigir do seu hardware.

---

## Como Parar o Painel
```bash
docker compose down
```

---

## 🇬🇧 English

This repository provides the configuration to deploy **Portainer Community Edition (CE)** using Docker Compose. Portainer is a powerful web-based graphical user interface (GUI) that simplifies Docker environment management, allowing you to monitor containers, images, volumes, and networks without using the command line.

It is the perfect centralized tool to track the real-time status of all your running setups (such as RTMP Streaming, AI RAG, and Medical AI environments).

### Components & Network Ports
* **Secure Web Interface (HTTPS):** `9443` (Main port used to access the graphical dashboard).
* **Agent Tunnel / HTTP Port:** `8000` (Used for internal communication and remote endpoints).
* **Persistent Volume (`portainer_data`):** Mapeado no Compose to ensure created users, encryption keys, and configurations are preserved across restarts or updates.

### Prerequisites
* [Docker & Docker Compose](https://docker.com) installed and running on the host machine.
* [Git](https://git-scm.com) to download the repository.

---

## How to Run the Project (Step-by-Step)

### 1. Clone (Pull) the Repository
Open your terminal inside the chosen directory and deploy the code:
```bash
git clone https://github.com/Lavbella/portainer
cd portainer
```

### 2. Launch the Dashboard via Docker Compose
In your terminal, inside the folder containing the `docker-compose.yml` file, run the command to build and launch the environment seamlessly:
```bash
# Ensure clean recreation and start in detached mode
docker compose down -v
docker compose up -d --build
```
*Docker Compose will automatically initialize the `portainer_data` volume if it does not exist yet.*

### 3. First Access and Setup
1. Launch your web browser and navigate to:
   * **URL:** [https://localhost:9443](https://localhost:9443)
2. **Security Warning:** The browser will show a warning due to the self-signed SSL certificate. Click **"Advanced"** and select **"Proceed to localhost (unsafe)"**.
3. **Create User:** Choose a username (default: `admin`) and set up a strong password (minimum 12 characters).
4. **Connect to Docker:** Click on the **"Get Started"** button to automatically link Portainer with your machine's local Docker daemon.

---

## Useful Features for Your Projects

* **Live Log Tracking:** Click the document icon next to your Streamlit or Nginx container to read application logs live inside your browser.
* **Automated Cleanup (Prune):** Wipe stale Gemma 3 images or duplicated ChromaDB volumes left over from your tests with a single click in the *Images* or *Volumes* tabs.
* **Hardware Statistics:** Monitor exact CPU and RAM consumption generated by your local AI models or RPA bots directly from the resource graphs.

---

## How to Stop the Dashboard
```bash
docker compose down
```

---

## License / Licença
This deployment workflow is shared under the MIT License. Portainer CE itself is governed by its own open-source licensing terms.
