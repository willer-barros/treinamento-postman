🚀 Tutorial Completo de Postman para APIs
Bem-vindo ao guia definitivo de Postman! Este tutorial foi desenvolvido para levar você do zero ao domínio de testes de APIs, ideal para estudantes e desenvolvedores que desejam documentar e validar suas integrações no GitHub.

1. Introdução ao Postman
O Postman é uma plataforma colaborativa para desenvolvimento de APIs. Ele simplifica cada etapa do ciclo de vida da API e automatiza testes, permitindo que desenvolvedores criem, testem, documentem e monitorem APIs de forma visual e eficiente.

Por que usar?

Interface Visual: Elimina a necessidade de escrever código complexo apenas para testar um endpoint.
Colaboração: Facilita o compartilhamento de collections com equipes.
Automação: Permite criar scripts de teste em JavaScript.
Documentação: Gera documentação automática baseada nas suas requisições.

Postman
API development platform
Wikipedia
postman.com
Postman (software)
2. Instalação e Configuração
Passo a Passo
Acesse o site oficial do Postman e baixe a versão para o seu sistema operacional (Windows, macOS ou Linux).
Instale o aplicativo e crie uma conta gratuita (recomendado para sincronizar dados na nuvem).
Ao abrir, você verá a interface principal com a barra de criação de requisições no topo.
Interface Principal
Sidebar Lateral: Acesso a Collections, Environments e Mock Servers.
Barra de Endereço: Onde você insere a URL da API e seleciona o método HTTP (GET, POST, PUT, DELETE).
Painel de Resposta: Exibe o status, tempo de resposta, tamanho e o corpo (body) da resposta do servidor.

Postman download and installation guide

Ver tudo
3. Criando sua Primeira Requisição
Vamos praticar com uma API pública de teste (ex: jsonplaceholder.typicode.com). 

Requisição GET (Listar Dados)
Clique no botão + para abrir uma nova aba.
Selecione o método GET.
Insira a URL: https://jsonplaceholder.typicode.com/posts.
Clique em Send.
Resultado: Você verá uma lista de objetos JSON no painel inferior com status 200 OK.
Requisição POST (Criar Dados)
Crie uma nova requisição e selecione o método POST.
URL: https://jsonplaceholder.typicode.com/posts.
Vá para a aba Body.
Selecione a opção raw e, no menu suspenso ao lado, escolha JSON.
Insira o seguinte conteúdo:
{
    "title": "Meu Primeiro Post",
    "body": "Aprendendo Postman no GitHub.",
    "userId": 1
}

Clique em Send. O servidor responderá com o objeto criado e um novo id.
4. Organização com Collections
Collections são pastas que agrupam requisições relacionadas, facilitando a organização e o compartilhamento.

Como Criar
Na sidebar lateral, clique em Collections > Create Collection.
Dê um nome (ex: "API de Usuários") e uma descrição.
Para adicionar uma requisição existente, clique nos três pontos da requisição > Add to Collection.
Para criar uma nova diretamente na collection, clique nos três pontos da collection > Add Request.
Execução em Massa (Collection Runner)
O Collection Runner permite executar todas as requisições de uma collection sequencialmente.

Clique no nome da Collection.
Selecione a aba Run.
Configure as iterações e clique em Run [Nome da Collection]. Isso é vital para testes de regressão.

Postman collections best practices

Ver tudo
5. Variáveis e Environments
Variáveis permitem tornar suas requisições dinâmicas, evitando a repetição de URLs base ou tokens de autenticação.

Tipos de Variáveis
Global: Acessível em toda a workspace.
Environment: Específico para um contexto (ex: "Desenvolvimento", "Produção").
Collection: Restrito àquela collection.
Local: Válida apenas durante a execução de um script específico.
Configurando um Environment
Clique no ícone de olho ou Environment no canto superior direito.
Crie um novo environment (ex: "Dev").
Adicione variáveis:
base_url: https://api.dev.exemplo.com
token: xyz123
Ative o environment selecionando-o no menu suspenso.
Use nas requisições com a sintaxe {{nome_variavel}}: GET {{base_url}}/usuarios

Postman environments vs globals site:reddit.com

Ver tudo
6. Testes Automatizados com JavaScript
O Postman utiliza a biblioteca Chai.js para asserções. Os testes são escritos na aba Tests de cada requisição.

Exemplo de Script de Teste
Na aba Tests de uma requisição GET de usuário:

// Verifica se o status code é 200
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Verifica se o tempo de resposta é menor que 500ms
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// Verifica se o corpo contém um campo específico
pm.test("Body contains user ID", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("id");
});

// Salva um dado da resposta em uma variável para usar na próxima requisição
var jsonData = pm.response.json();
pm.environment.set("user_id", jsonData.id);

Ao executar a requisição, vá na aba Test Results para ver se os testes passaram (verde) ou falharam (vermelho).


Postman test scripts examples Chai.js

Ver tudo
7. Mock Servers
Mock Servers simulam uma API real antes mesmo de ela existir, permitindo que o frontend trabalhe paralelamente ao backend.

Criando um Mock
Crie uma Collection com exemplos de respostas para cada endpoint (Use a funcionalidade Examples ao lado do botão Send).
Clique nos três pontos da Collection > Mock Collection.
O Postman gerará uma URL pública que imita sua API.
Ao fazer uma requisição para essa URL, o Postman retornará os exemplos que você configurou.
8. Documentação e Exportação para GitHub
Uma das maiores vantagens do Postman é a geração automática de documentação legível.

Gerando Documentação
Vá até a sua Collection.
Clique na aba Documentation. 
O Postman cria automaticamente uma página com descrições, parâmetros e exemplos de código para cada requisição. Você pode editar o texto em Markdown para adicionar detalhes. 
Exportando para o GitHub
Para compartilhar seu trabalho no GitHub como um arquivo estático ou para que outros importem:

Clique nos três pontos da Collection > Export.
Escolha o formato Collection v2.1 (recomendado).
Baixe o arquivo .json.
No seu repositório GitHub, faça o upload deste arquivo JSON.
Dica Pro: No README.md do seu repositório, adicione um botão "Run in Postman" gerado pelo próprio Postman (botão Share > Run in Postman) para que os alunos importem a collection com um clique.
[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/SEU_ID_DA_COLLECTION)


Export Postman collection to GitHub README

Ver tudo
9. Dicas Finais para Alunos
Use Snippets: Na aba Tests, o painel direito oferece "Snippets" com códigos prontos para testes comuns (status, tempo, JSON). 
Pré-requisitos (Pre-request Script): Use a aba Pre-request Script para gerar timestamps, assinaturas HMAC ou tokens dinâmicos antes da requisição ser enviada.
Monitoramento: Configure monitores para rodar suas collections em intervalos regulares e verificar a saúde da API.
Atalhos: Aprenda atalhos como Ctrl+Enter (enviar requisição) para ganhar agilidade.
Este tutorial cobre os fundamentos essenciais. A prática constante com APIs reais é a chave para dominar o Postman.