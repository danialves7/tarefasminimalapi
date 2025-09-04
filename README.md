Oi pessoal, espero que estejam bem. 

Minimal API de Tarefas (Todo List)

Este projeto é uma Minimal API desenvolvida em .NET, com objetivo de demonstrar a criação de uma API simples para gerenciamento de tarefas (CRUD básico).

Minimal APIs são um recurso do .NET 6+ que permitem criar endpoints sem a necessidade de utilizar Controllers ou a estrutura completa de um projeto MVC, tornando o código mais enxuto e direto.

🚀 Tecnologias utilizadas

.NET 6/7/8

Entity Framework Core (com banco em memória)

Swagger (para documentação e testes)

⚙️ Funcionalidades

Criar uma tarefa

Listar todas as tarefas

Buscar uma tarefa por ID

Atualizar uma tarefa

Excluir uma tarefa

▶️ Como executar o projeto

Clone este repositório:

git clone https://github.com/seu-usuario/seu-repositorio.git


Entre na pasta do projeto:

cd seu-repositorio


Execute o projeto:

dotnet run


A API estará disponível em:

https://localhost:7218

🧪 Testando a API

Você pode testar os endpoints diretamente pelo Swagger:

https://localhost:7218/swagger


Ou utilizando ferramentas como Postman, Insomnia ou cURL.

Exemplos de requisições

Criar uma tarefa
POST /todoitems

{
  "name": "Estudar C#",
  "isComplete": false
}


Listar tarefas
GET /todoitems

Buscar tarefa por ID
GET /todoitems/{id}

Atualizar tarefa
PUT /todoitems/{id}

{
  "id": 1,
  "name": "Estudar Minimal APIs",
  "isComplete": true
}


Excluir tarefa
DELETE /todoitems/{id}

📖 Observações

Este projeto utiliza banco em memória para simplificar os testes (os dados não são persistidos ao reiniciar a aplicação).

Por ser uma Minimal API, não existem Controllers. Os endpoints são mapeados diretamente no Program.cs.
