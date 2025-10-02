# Instruções de Instalação e Deploy do Pró Reps CRM (Fullstack)

Este documento contém as instruções detalhadas para implantar o sistema Pró Reps CRM, incluindo o frontend (React) e o backend (Flask), na sua hospedagem HostGator.

## 1. Visão Geral do Projeto

O projeto Pró Reps CRM é uma aplicação fullstack composta por:

*   **Frontend:** Desenvolvido em React, responsável pela interface do usuário.
*   **Backend:** Desenvolvido em Flask (Python), responsável pela lógica de negócios, comunicação com o banco de dados e API RESTful.

## 2. Estrutura do Pacote de Deploy

O arquivo ZIP final (`pro-reps-crm-fullstack-deploy.zip`) contém a seguinte estrutura:

```
pro-reps-crm-fullstack-deploy/
├── frontend/             # Contém os arquivos de build do React (HTML, CSS, JS, .htaccess)
│   ├── index.html
│   ├── assets/
│   └── .htaccess
├── backend/              # Contém o código-fonte do backend Flask
│   ├── src/
│   │   ├── main.py
│   │   ├── main_test.py
│   │   ├── models/
│   │   ├── routes/
│   │   └── database/     # Contém o arquivo SQLite de teste (app_test.db)
│   ├── venv/             # Ambiente virtual Python (opcional, pode ser recriado no servidor)
│   ├── requirements.txt  # Dependências Python do backend
│   └── ... (outros arquivos do backend)
└── INSTALACAO_COMPLETA.md # Este arquivo de instruções
```

## 3. Pré-requisitos na HostGator

Certifique-se de que sua hospedagem HostGator possui:

*   **Acesso SSH:** Essencial para instalar dependências Python e gerenciar o backend.
*   **Python 3.x:** Versão 3.8 ou superior recomendada.
*   **MySQL Database:** Um banco de dados MySQL configurado e com credenciais de acesso (nome do banco, usuário, senha, host).
*   **Apache/Nginx:** Servidor web para servir o frontend e rotear requisições para o backend (geralmente já configurado pela HostGator).

## 4. Deploy do Backend (Flask)

### 4.1. Upload dos Arquivos

1.  Conecte-se à sua hospedagem via SSH ou use o Gerenciador de Arquivos do cPanel.
2.  Crie um diretório para o backend fora da `public_html`, por exemplo, `~/pro-reps-crm-backend/`.
3.  Faça upload de todo o conteúdo da pasta `backend/` do pacote de deploy para `~/pro-reps-crm-backend/`.

### 4.2. Configuração do Ambiente Virtual e Dependências

1.  Acesse o diretório do backend via SSH:
    ```bash
    cd ~/pro-reps-crm-backend
    ```
2.  Crie um ambiente virtual Python (se ainda não tiver um):
    ```bash
    python3 -m venv venv
    ```
3.  Ative o ambiente virtual:
    ```bash
    source venv/bin/activate
    ```
4.  Instale as dependências Python:
    ```bash
    pip install -r requirements.txt
    ```

### 4.3. Configuração do Banco de Dados MySQL

1.  No cPanel, crie um banco de dados MySQL e um usuário com acesso a ele, se ainda não tiver feito.
2.  Edite o arquivo `~/pro-reps-crm-backend/src/main.py` e atualize a linha `SQLALCHEMY_DATABASE_URI` para apontar para o seu banco de dados MySQL. Substitua `seus_dados_aqui` pelas suas credenciais:
    ```python
    app.config["SQLALCHEMY_DATABASE_URI"] = "mysql+pymysql://USUARIO:SENHA@HOST/NOME_DO_BANCO"
    ```
    *   **USUARIO:** Nome de usuário do seu banco de dados MySQL.
    *   **SENHA:** Senha do usuário do seu banco de dados MySQL.
    *   **HOST:** Geralmente `localhost` ou o IP do servidor MySQL fornecido pela HostGator.
    *   **NOME_DO_BANCO:** Nome do banco de dados MySQL que você criou.

3.  **Inicialize o banco de dados e crie as tabelas:**
    ```bash
    python3 -c "from src.main import app, db; with app.app_context(): db.create_all(); from src.models.user import User; User.create_default_users()"
    ```
    Este comando criará todas as tabelas definidas nos modelos e os usuários padrão. Se você já tem dados, pode pular a parte de `User.create_default_users()` ou ajustar conforme necessário.

### 4.4. Execução do Backend (Gunicorn/WSGI)

Para rodar o Flask em produção, é recomendado usar um servidor WSGI como Gunicorn. A HostGator geralmente oferece suporte a isso.

1.  Instale o Gunicorn no seu ambiente virtual:
    ```bash
    pip install gunicorn
    ```
2.  Crie um arquivo `.htaccess` na sua `public_html` (ou no diretório do seu domínio) para rotear as requisições `/api` para o seu backend Flask. **Este é um exemplo, pode precisar de ajustes dependendo da sua configuração da HostGator:**
    ```apache
    # .htaccess na public_html
    RewriteEngine On
    RewriteCond %{REQUEST_URI} ^/api
    RewriteRule ^(.*)$ http://127.0.0.1:5000/$1 [P,L]
    ```
    *   **Importante:** O `127.0.0.1:5000` deve ser o endereço e porta onde seu Gunicorn estará escutando. A HostGator pode ter um método específico para configurar proxies reversos ou aplicativos Python. Consulte a documentação da HostGator ou o suporte técnico para a configuração exata do WSGI/Gunicorn.

3.  Inicie o Gunicorn (você pode usar `nohup` para que ele continue rodando após fechar o SSH):
    ```bash
    nohup gunicorn --bind 127.0.0.1:5000 wsgi:app &> gunicorn.log &
    ```
    *   `wsgi:app` assume que você tem um arquivo `wsgi.py` que expõe sua aplicação Flask como `app`. Se seu `main.py` é o ponto de entrada, você pode precisar de um `wsgi.py` simples:
        ```python
        # wsgi.py
        from src.main import app as application
        
        if __name__ == "__main__":
            application.run()
        ```
        E então o comando seria `nohup gunicorn --bind 127.0.0.1:5000 wsgi:application &> gunicorn.log &`.

## 5. Deploy do Frontend (React)

### 5.1. Upload dos Arquivos

1.  **Backup da Versão Anterior:** No cPanel, renomeie a pasta `public_html` atual (ou a pasta do seu domínio) para `public_html_backup_$(date +%Y%m%d)` para ter um backup.
2.  Faça upload de todo o conteúdo da pasta `frontend/` do pacote de deploy para a sua pasta `public_html` (ou a pasta do seu domínio) no cPanel. Certifique-se de que o arquivo `.htaccess` (que está dentro da pasta `frontend/`) seja enviado e esteja na raiz da `public_html`.

### 5.2. Verificação

1.  Acesse seu domínio no navegador.
2.  Verifique o console do navegador (F12) para quaisquer erros de rede ou JavaScript.
3.  Tente fazer login com as credenciais padrão:
    *   **Email:** `admin@proreps.com`
    *   **Senha:** `admin123`

## 6. Solução de Problemas Comuns

*   **Erro 500 (Internal Server Error) no Backend:** Verifique os logs do Gunicorn (`gunicorn.log`) e os logs de erro do Apache/Nginx na HostGator.
*   **Erro de CORS:** Certifique-se de que o backend Flask está configurado para permitir requisições do seu domínio. A linha `CORS(app)` no `main.py` já deve estar configurada para isso.
*   **Frontend não carrega:** Verifique se todos os arquivos do frontend foram enviados corretamente para `public_html` e se o `.htaccess` está configurado para o roteamento do React.
*   **Problemas de Banco de Dados:** Verifique as credenciais do MySQL no `main.py` e se o banco de dados foi inicializado corretamente.

Se você encontrar dificuldades, forneça os logs de erro e as configurações relevantes para que eu possa ajudar a depurar.
