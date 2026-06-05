 Sistema Corporativo de Gestão de Colaboradores

Integrantes

 Gabriel Henrique
 Kaique Nunes
Haniel Souza
  Matheus Pereira
 Descrição do Sistema

O Sistema Corporativo de Gestão de Colaboradores foi desenvolvido para permitir o cadastro, consulta, atualização e exclusão de informações de colaboradores de uma empresa. O projeto possui integração entre frontend, backend e banco de dados MySQL, seguindo o padrão CRUD.

 Tecnologias Utilizadas

 Frontend

 HTML5
 CSS3
  JavaScript

 Backend
Node.js
Express.js

 Banco de Dados

 MySQL

 Ferramentas

 Postman
  Git
 GitHub



Exemplo de criação:
sql
CREATE TABLE colaboradores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100),
    cargo VARCHAR(100),
    salario DECIMAL(10,2),
    departamento VARCHAR(100)
);


Instruções para Execução do Projeto

1. Clonar o Repositório

```bash
git clone URL_DO_REPOSITORIO
```

 2. Instalar Dependências


npm install


3. Configurar Banco de Dados

Criar o banco de dados MySQL e executar o script de criação da tabela.

4. Executar o Backend

bash
node server.js


5. Executar o Frontend

Abrir o arquivo `index.html` no navegador.

Funcionalidades Implementadas

Create

Cadastro de novos colaboradores.

Read

Listagem de todos os colaboradores cadastrados.

Update

Atualização dos dados dos colaboradores.

Delete

Remoção de colaboradores do sistema.

Funcionamento da API

GET

Lista todos os colaboradores.

POST

Cadastra um novo colaborador.

PUT

Atualiza um colaborador existente.

DELETE

Remove um colaborador.

integração com MySQL

A aplicação realiza conexão com o banco de dados MySQL utilizando Node.js e a biblioteca mysql2. Todas as operações CRUD são persistidas diretamente no banco de dados.

Testes Realizados no Postman

Foram realizados testes para:

Cadastro de colaboradores (POST)
Consulta de colaboradores (GET)
Atualização de colaboradores (PUT)
Exclusão de colaboradores (DELETE)

Todos os endpoints retornaram respostas adequadas e compatíveis com as operações solicitadas.

Qualidade e Coerência dos Dados

Durante os testes foram cadastrados colaboradores com informações válidas, garantindo consistência dos dados armazenados no banco de dados.

Organização do Projeto

text
Projeto
│
├── Frontend
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── database
│   └── connection.js
│
├── server.js
├── package.json
└── README.md


 Conclusão

O projeto foi desenvolvido com sucesso, demonstrando a integração entre frontend, backend e banco de dados MySQL por meio das operações CRUD, seguindo boas práticas de organização e desenvolvimento web.
