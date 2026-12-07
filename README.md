☀️ SolarTrack — Sistema de Monitoramento e Simulação de Energia Solar
O SolarTrack é uma aplicação desenvolvida em Python para simular a produção e o consumo de energia solar, acompanhar indicadores de desempenho e apoiar a análise de resultados de um sistema fotovoltaico.

O projeto possui um painel web construído com Streamlit e uma API independente desenvolvida com FastAPI. A interface reúne ferramentas de simulação, relatórios, exportação de dados, gerenciamento de usuários, alertas e configurações administrativas.
Observação: parte das informações exibidas nos relatórios e no histórico é gerada por funções de simulação/dados demonstrativos. Os resultados não devem ser interpretados como medições reais de uma instalação fotovoltaica sem integração com uma fonte de dados real.

✨ Funcionalidades
🔋 Simulador de energia solar
- Simulação horária de produção e consumo de energia.
- Ajuste de parâmetros da simulação, como intensidade solar e consumo.
- Visualização da relação entre produção, consumo e excedente.
- Estimativas financeiras com parâmetros de tarifas e compensação.
- Indicadores e análise de viabilidade.
📊 Relatórios e análises
- Indicadores de energia gerada, consumida e excedente.
- Visualizações para análise do desempenho.
- Comparativos e análises por período.
- Exportação dos dados dos relatórios.
📥 Exportação de dados
A aplicação disponibiliza opções de exportação em diferentes formatos, incluindo:
- CSV;
- Excel;
- JSON;
- PDF.
A disponibilidade de cada formato depende da página e das opções selecionadas na interface.
🚨 Alertas e monitoramento
- Análise de excedentes e períodos de déficit.
- Classificação de alertas por nível de criticidade.
- Histórico de alertas.
- Recomendações relacionadas ao desempenho simulado.
- Opções de notificação por e-mail, mediante configuração SMTP.
👤 Usuários e configurações
- Tela de autenticação do painel.
- Cadastro e gerenciamento de usuários.
- Configurações administrativas.
- Opções de configuração de e-mail.
- Visualização de logs e ferramentas de manutenção.
🧰 Tecnologias utilizadas
Tecnologia	Utilização
Python	Linguagem principal
Streamlit	Interface web e painel administrativo
FastAPI	API REST
Uvicorn	Servidor ASGI para executar a API
SQLAlchemy	Mapeamento objeto-relacional
SQLite	Banco de dados utilizado pela API
Pandas e NumPy	Manipulação e geração de dados
Plotly e Matplotlib	Gráficos e visualizações
Streamlit Authenticator	Autenticação do painel
Python-JOSE	Criação e validação de tokens JWT
Passlib	Hash e verificação de senhas
PyYAML	Leitura e gravação de configurações de usuários
OpenPyXL e FPDF2	Exportação de planilhas e relatórios PDF


📁 Estrutura do projeto
projeto_solar_v2/
├── backend/
│   ├── auth.py                 # Hash de senhas e autenticação JWT
│   ├── database.py             # Conexão e sessão do SQLite
│   ├── main.py                 # Rotas da API FastAPI
│   ├── models.py               # Modelos/tabelas do banco
│   └── dados.db                # Banco SQLite (gerado/utilizado pela API)
│
├── painel_admin/
│   ├── Home.py                 # Página inicial e autenticação
│   ├── shared.py               # Funções compartilhadas de autenticação
│   ├── utils.py                # Funções auxiliares e relatórios
│   ├── alertas.py              # Regras e análise de alertas
│   ├── email_utils.py          # Envio e teste de e-mails
│   ├── notificacoes.py         # Notificações da interface
│   ├── usuarios.yaml           # Configuração/credenciais dos usuários
│   ├── reset_admin.py          # Utilitário administrativo
│   ├── painel_admin/
│   │   ├── configuracoes.json  # Configurações do painel
│   │   └── logs/               # Registros da aplicação
│   └── pages/
│       ├── 1_Simulador.py
│       ├── 2_Cadastrar_Usuario.py
│       ├── 3_Relatorios.py
│       ├── 4_Exportacao.py
│       ├── 5_Alertas.py
│       └── Ajustes.py
│
├── requirements.txt            # Dependências Python
├── tart_projeto.bat            # Inicialização no Windows
└── README.md
⚙️ Requisitos
- Python instalado (o projeto foi desenvolvido/testado com Python 3.13 no ambiente enviado).
- Git, caso queira clonar o repositório.
- Windows para utilizar o arquivo .bat de inicialização automática. Em outros sistemas, os comandos podem ser executados manualmente.
🚀 Instalação e execução
1. Obter o projeto
Clone o repositório ou baixe os arquivos do projeto:
git clone https://github.com/ArissonSilva13/projeto_solar.git
cd projeto_solar
Se estiver utilizando o ZIP, extraia os arquivos e abra o terminal na pasta raiz do projeto.
2. Criar o ambiente virtual
Windows (PowerShell):
python -m venv venv
.\venv\Scripts\Activate.ps1
Linux/macOS:
python3 -m venv venv
source venv/bin/activate
3. Instalar as dependências
Com o ambiente virtual ativado:
python -m pip install --upgrade pip
pip install -r requirements.txt
4. Iniciar a aplicação
Há duas formas de executar o projeto.
Opção A — Inicialização automática no Windows
Na pasta raiz do projeto, execute:
tart_projeto.bat
O arquivo abre um terminal para a API e outro para o painel Streamlit.
Opção B — Inicialização manual
Abra dois terminais na raiz do projeto e ative o ambiente virtual em ambos.

Terminal 1 — API FastAPI:
cd backend
uvicorn main:app --reload
A API ficará disponível em:
- API: http://127.0.0.1:8000
- Documentação interativa: http://127.0.0.1:8000/docs
Terminal 2 — Painel Streamlit:
cd painel_admin
streamlit run Home.py
O painel ficará disponível em:
- http://localhost:8501
🔌 Endpoints disponíveis na API
A API implementada em backend/main.py disponibiliza as seguintes rotas:
Método	Rota	Descrição
GET	/	Verifica se a API está ativa
POST	/dados	Registra valores de energia gerada e consumida
GET	/dados	Lista os registros de energia após validação do token
POST	/cadastrar	Cadastra usuário na base da API
POST	/login	Autentica usuário e retorna token JWT


A documentação interativa pode ser acessada em http://127.0.0.1:8000/docs enquanto a API estiver em execução.

Importante: o cadastro e o login da API utilizam a tabela de usuários do SQLite. O painel Streamlit também possui seu próprio fluxo de autenticação baseado no arquivo painel_admin/usuarios.yaml. Esses mecanismos estão implementados em componentes distintos.
🗃️ Banco de dados
A API utiliza SQLite, configurado em backend/database.py, com o arquivo dados.db. As tabelas são criadas pela aplicação a partir dos modelos definidos em backend/models.py:
- dados_energia: registra data/hora, energia gerada e energia consumida.
- usuarios: armazena e-mail e hash da senha dos usuários da API.
O banco pode ser criado automaticamente quando a API é iniciada. Mantenha cópias de segurança dos dados importantes antes de realizar alterações.
🔐 Cuidados de segurança antes de publicar ou implantar
Antes de disponibilizar o sistema em um servidor ou repositório público:
1. Não publique credenciais: revise usuarios.yaml, configuracoes.json, arquivos de banco de dados e logs antes de versioná-los.
2. Altere os segredos padrão: a chave JWT e os parâmetros de cookie/autenticação devem ser transferidos para variáveis de ambiente ou mecanismo seguro de configuração.
3. Use senhas fortes: substitua credenciais de demonstração e force a troca de senhas iniciais.
4. Proteja o SMTP: não armazene senha de e-mail diretamente em arquivos versionados.
5. Revise o .gitignore: confirme que banco de dados, ambientes virtuais, logs, arquivos .env e dados pessoais não serão enviados ao Git.
6. Configure HTTPS e controles de acesso antes de expor a API ou o painel à internet.
O arquivo .gitignore já contém regras para ignorar, entre outros itens, ambientes virtuais, arquivos de banco de dados, logs e arquivos .env. Ainda assim, revise o histórico do Git e os arquivos que serão enviados.
🧪 Escopo atual e possíveis evoluções
O projeto reúne uma interface de simulação e análise e uma API para cadastro, autenticação e armazenamento de registros de energia. Para uso operacional em uma instalação real, algumas evoluções possíveis são:
- integrar inversores, medidores ou APIs de monitoramento para receber dados reais;
- persistir no banco os dados utilizados pelo painel e pelos relatórios;
- centralizar a autenticação do painel e da API;
- parametrizar segredos e configurações por variáveis de ambiente;
- adicionar testes automatizados e documentação dos fluxos;
- implementar controle de permissões por perfil.
👨‍💻 Desenvolvimento
Projeto desenvolvido como solução de monitoramento e simulação de energia solar, com foco em visualização de dados, análise de desempenho e apoio à tomada de decisão.
SolarTrack — Monitoramento, simulação e análise de energia solar.
