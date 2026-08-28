# desafio-dio-notebooklm-linux
Projeto prático do Desafio DIO utilizando o NotebookLM como ferramenta de aprendizagem ativa para documentar estudos em administração Linux, ambientes Kiosk e Docker

# 🐧 Miniguia de Estudos: Administração Linux, Kiosk Mode e Containers

## 🎯 Contexto e Objetivos
Este caderno temático foi criado para aprofundar o conhecimento prático em administração de sistemas operacionais Linux. O objetivo principal é documentar e estruturar o aprendizado sobre a customização de distribuições (como Ubuntu, Linux Lite e EndeavourOS), a configuração de ambientes dedicados (como a criação de um sistema web kiosk com autologin para o usuário `toten` usando Openbox) e a preparação da infraestrutura para orquestração de containers com Docker.

## 📚 Curadoria de Fontes
Para alimentar a Inteligência Artificial e garantir respostas precisas e aplicáveis ao mundo real, foram selecionadas as seguintes fontes abertas:
1. **[Ubuntu Command Line for Beginners](https://ubuntu.com/tutorials/command-line-for-beginners)**: Referência oficial para comandos essenciais, navegação no terminal e gestão de arquivos.
2. **[ArchWiki - Openbox](https://wiki.archlinux.org/title/Openbox)**: Documentação técnica detalhada sobre o gerenciador de janelas leve, leitura fundamental para a construção de interfaces de kiosk e customização de desktops.
3. **[Docker Engine Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)**: Guia oficial para provisionamento de ambientes de containerização em distros baseadas em Debian.

## 🛠️ Engenharia de Prompts e "Cicatrizes"

Durante o estudo com a IA, testei diferentes abordagens para extrair configurações exatas. Abaixo está o registro (*troubleshooting*) do processo:

**Teste 1: Configuração de Kiosk**
*   **Prompt Inicial:** *"Como criar um modo kiosk no Linux?"*
*   **A "Cicatriz" (Troubleshooting):** A IA retornou um guia muito genérico, focando em soluções comerciais fechadas ou tutoriais desatualizados para Wayland que não se aplicavam bem a hardwares mais modestos.
*   **Prompt Refinado:** *"Crie um passo a passo para configurar um web kiosk no Linux Lite utilizando Openbox. Inclua os scripts de display do XFCE e como configurar o autologin especificamente para o usuário `toten`."*
*   **Resultado:** A resposta foi cirúrgica, fornecendo os caminhos exatos para os arquivos de configuração do `lightdm` e a estrutura do arquivo `autostart` do Openbox.

**Teste 2: Gestão de Pacotes e Distribuições**
*   **Prompt Inicial:** *"Me explique como instalar programas no Linux."*
*   **A "Cicatriz":** A resposta foi básica demais, ignorando as diferenças cruciais entre os ecossistemas utilizados em produção.
*   **Prompt Refinado:** *"Crie uma tabela comparativa com exemplos práticos de comandos para gerenciamento de pacotes e serviços de rede entre distribuições baseadas em Debian (Ubuntu/Linux Lite) usando `apt` e distribuições baseadas em Arch (EndeavourOS) usando `pacman` ou `yay`."*
*   **Resultado:** A IA gerou um excelente comparativo, facilitando a transição mental entre os comandos de atualização e instalação nos diferentes ambientes de servidor e desktop.

## 📓 Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados
*   **Arquitetura e Permissões:** O Linux trata tudo como arquivo. A gestão de permissões (`chmod`, `chown`) é a primeira linha de defesa, definindo quem pode ler, gravar ou executar processos críticos no sistema.
*   **Kiosk Mode com Openbox:** Para transformar um PC em um terminal de acesso único (kiosk), a interface gráfica completa (como XFCE) é substituída por um gerenciador de janelas ultra-leve (Openbox). A configuração exige forçar o autologin do usuário no gerenciador de sessão (ex: LightDM) e criar um script de `autostart` que inicie o navegador em tela cheia, desativando proteções de tela e gerenciamento de energia.
*   **Preparação para Docker:** A base de um servidor Linux moderno envolve a instalação correta do *daemon* do Docker e a adição do usuário operacional ao grupo `docker` (para evitar o uso constante e perigoso do `sudo`). Exige também atenção à configuração de IPs estáticos para garantir que os volumes e containers mantenham conectividade consistente.

### 📖 Glossário
*   **Openbox:** Um gerenciador de janelas altamente configurável, sem painéis ou ícones de desktop por padrão. Ideal para sistemas restritos ou minimalistas.
*   **LightDM:** Gerenciador de exibição (*display manager*) responsável por iniciar o servidor gráfico e gerenciar a tela de login (ou automatizar o autologin).
*   **Daemon:** Um programa de computador que roda em segundo plano de forma silenciosa, prestando serviços essenciais ao sistema operativo (ex: `dockerd`).
*   **Servidor X (X11):** O sistema básico que fornece as ferramentas e protocolos para construir interfaces gráficas em sistemas Unix-like.

### 🔄 Prompts Reutilizáveis
Guarde estes prompts para revisar o conteúdo ou expandir seus estudos no futuro:
1. *"Atue como um SysAdmin sênior e revise este script bash. Identifique possíveis falhas de segurança e sugira melhorias focadas em estabilidade."*
2. *"Quais são os logs do sistema (via `journalctl` ou em `/var/log/`) que devo analisar primeiro se o autologin do Openbox falhar durante o boot?"*
3. *"Crie um checklist de hardening básico para um servidor Ubuntu que vai rodar containers expostos à internet via Cloudflare Tunnels."*
