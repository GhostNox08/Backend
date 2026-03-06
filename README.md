# Conteúdos 📖

* [Tecnologias utilizadas](#tecnologias-utilizadas-)
* [Pré-requisitos](#pré-requisitos-)
* [Como rodar o projeto](#rodando-o-projeto-️)
  *[.env](#env-)
* [Documentação API](#documentação-api-)
  * [Swagger](#swagger-doc)
  * [Post - Cadastrar Intérprete](#post---cadastrar-intérprete)
  * [Get - Retornar intérprete por id](#get---retornar-intérprete-por-id)
  * [Get - Retornar intérpretes por língua](#get---buscar-intérpretes-por-língua)
* [Features](#features-)
* [Estrutura de pastas e arquivos](#estrutura-de-pastas-e-arquivos-)
  * [Explicação](#explicação-)
* [Vídeos e referências](#vídeos-e-referências-️)

# Tecnologias utilizadas 📱
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![Maven](https://img.shields.io/badge/apache_maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)

# Pré-requisitos 🔍
- Possuir Java 21.
- Possuir o Maven 3.9.9.
- Possui Docker.
# Rodando o projeto 🛠️

- Clone o repositório do projeto:
```git
git clone http://mackcloud.mackenzie.br/gitlab/internship/interpret.git
```
- Abra o repositório:
```commandline
cd project/backend/interpret
```

- Certifique-se de que os contêineres Docker estão sendo executados:
```commandline
docker ps
```

Veja [aqui](../../README.md#backend-e-bff---java-spring-boot) sobre como executar o docker compose.

---
### .env 🔒
Crie um arquivo .env na raiz do projeto --- pasta que contém o pom.xml

Copie as propriedades do .env.example e cole no .env.

Preencha a propriedade DATABASE com o POSTGRES_DB que foi preenchido no .env da pasta [postgresql](../../../postgresql/).

Preencha a propriedade DB_USERNAME e DB_PASSWORD com o POSTGRES_USER e POSTGRES_PASSWORD do .env da pasta [postgresql](../../../postgresql/).

---
- Para rodar no Maven execute os seguintes comandos:
```commandline
mvn clean install
```
```commandline
mvn spring-boot:run
```
- Para encerrar o programa no Windows: pressione CTRL + C


É possível rodar também pela IDE IntelliJ:
1. Abra a pasta src/main/java/com.backend.interpret
2. Clique com o botão direito em 'InterpretApplication'
3. Clique em 'Run 'InterpretAppli...main()' '

O servidor estará rodando na porta 8081.

# Documentação API 📄

### SWAGGER DOC 
![Swagger](https://img.shields.io/badge/-Swagger-%23Clojure?style=for-the-badge&logo=swagger&logoColor=white) 
Para consultar a documentação completa no swagger, rode o projeto e acesse a URL: 
http://localhost:8081/api/v1/swagger-ui-custom.html

Você encontrará esta página:
![Swagger Homepage](../assets/swagger-home-page.png)

Esta página contém os todos os métodos das classes para chamadas de API da pasta controller.

Você pode consultar o que o método faz, quais parâmetros são necessários para a requisição e qual será a resposta:
![Swagger get intérprete](../assets/swagger-get-buscar-interprete.png) 
## POST - Cadastrar Intérprete
**Descrição:** Realiza o cadastro do intérprete de acordo com os dados informados no corpo da requisição.
**URL**: http://localhost:8081/api/v1/interprete

### Corpo do request:
```json
{
	"nome": string,
	"sobrenome": string,
	"email": string,
	"senha": string,
	"cpf": string,
	"telefone": string,
	"genero": string,
	"uf": string,
	"cidade": string,
	"endereco": string,
	"complemento": string,
	"lingua": string
}
```

**IMPORTANTE:** Os atributos acima devem ser exatamente iguais!

### Corpo do response
#### (201) - CREATED
```json
{
	"success": true,
	"message": "Interpréte cadastrado com sucesso.",
	"data": null,
	"HttpStatus": 201
}
```

## GET - Retornar intérprete por id
**Descrição:** Retorna o intérprete de acordo com o id informado.

**URL**: http://localhost:8081/api/v1/interprete/{id}

### Corpo do request:
- Vazio

### Parâmetros
- insira o id do intérprete na URL
- Exemplo: http://localhost:8081/api/v1/interprete/1



### Corpo do response
#### (200) - OK
**Descrição:** Intérprete encontrado.
```json
{
  "success": true,
  "message": string,
  "data": {
    "id": int,
    "nome": string,
    "email": string,
    "uf": string,
    "cidade": string,
    "linguas": array
  },
  "HttpStatus": 200
}
```

#### (404) - NOT FOUND
**Descrição:** Interprete não foi encontrado/id não existe.
```json
{
	"success": false,
	"message": "Interprete não encontrado",
	"data": null,
	"HttpStatus": 404
}
```

## GET - Buscar intérpretes por língua
**Descrição:** Retorna todos os intérpretes que dominam a língua especificada.
***URL:** http://localhost:8081/api/v1/interprete/lingua/{lingua}
### Corpo do request:
- Vazio

## Parâmetros
- insira a língua desejada na URL
Exemplo: http://localhost:8081/api/v1/interprete/lingua/ingles

### Corpo do response
### (200) - OK
**Descrição:** Lista de intérpretes que dominam a língua especificada.

``` json
{
  "success": true,
  "message": "",
  "data": [
    {
      "id": int,
      "nome": string,
      "email": string,
      "uf": string,
      "cidade": string,
      "linguas": array
    },
    ...
  ],
  "HttpStatus": 200
}
```

- Observação: Se nenhum intérprete for encontrado para a língua especificada, o campo message conterá "Nenhum intérprete encontrado para esta língua." e o campo data conterá uma lista vazia.

# Features 🤖
- [x] Cadastro intérprete com foto e currículo.
- [x] Atualizar agenda de intérprete.
- [x] Intérprete visualizar sua agenda/disponbilidade.
- [ ] Editar/atualizar dados do intérprete.
- [x] Cadastro de audiência.
- [ ] Editar/atualizar audiência.
- [x] Enviar e-mail para intérpretes necessários para uma audiência.
- [x] Intérprete aceitar e-mail de uma audiência.
- [x] Servidor registar uma audiência.
- [x] Servidor visualizar audiências registradas.

# Estrutura de pastas e arquivos 🗂️
```
📦interpret
 ┣ 📂.mvn
 ┃ ┗ 📂wrapper
 ┃ ┃ ┗ 📜maven-wrapper.properties
 ┣ 📂src
 ┃ ┣ 📂main
 ┃ ┃ ┣ 📂java
 ┃ ┃ ┃ ┗ 📂com
 ┃ ┃ ┃ ┃ ┗ 📂backend
 ┃ ┃ ┃ ┃ ┃ ┗ 📂interpret
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂config
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CorsConfig.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜JavaMailSenderConfig.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂controller
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaController.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthController.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteController.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServidorController.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂dto
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AgendaRequest.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AgendaResponse.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaLimitedResponse.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaRequest.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaResponse.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DisponibilidadeResponse.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜IdResponse.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteAgendaRequest.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteRequest.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteResponse.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ListResponseData.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜MeRequest.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ResponseData.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServidorRequest.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂enums
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AndamentoTipo.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModalidadeTipo.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServicoTipo.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂exceptions
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂handler
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜GlobalExceptionHandler.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AndamentoModifyingException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaNotFoundException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteAlreadyExistsException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteInvalidCpfException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteInvalidEmailException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteNotAuthorizedException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteNotFoundException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LinguaInvalidaException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModalidadeInvalidException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModalidadeNotFoundException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RequestInvalidException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜SendEmailException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServiceInvalidException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServiceNotFoundException.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂model
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Agenda.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Andamento.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Audiencia.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Curriculo.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DadosPessoais.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Dia.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Disponibilidade.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Endereco.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Foto.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Horario.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Interprete.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Lingua.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Modalidade.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜Servico.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜Servidor.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂repository
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AgendaRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AndamentoRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜CurriculoRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DadosPessoaisRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DiaRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜DisponibilidadeRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EnderecoRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜FotoRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜HorarioRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜LinguaRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ModalidadeRespository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServicoRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜ServidorRepository.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂service
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AudienciaService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜AuthService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜EmailService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜InterpreteService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜RedisSessionService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜ServidorService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜TokenService.java
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜InterpretApplication.java
 ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┣ 📂db
 ┃ ┃ ┃ ┃ ┗ 📂migration
 ┃ ┃ ┃ ┃ ┃ ┗ 📜V1__create_table_and_insert_into.sql
 ┃ ┃ ┃ ┗ 📜application.properties
 ┃ ┗ 📂test
 ┣ 📜.gitattributes
 ┣ 📜.gitignore
 ┣ 📜mvnw
 ┣ 📜mvnw.cmd
 ┣ 📜pom.xml
 ┗ 📜README.md
 ```

### Explicação 📕

📦interpret
 - 📂 src/main pasta principal da aplicação.
 - 📂 test: pasta para testes unitários.
 - 📜 pom.xml: arquivo de dependências do projeto.
 - 📜 mvnw e mvnw.cmd: arquivos maven.

📂 src/main
 - 📂 resources: pasta que possui configurações do projeto
 - 📂 java/com/backend/interpret: pasta que possui o código fonte da aplicação.

📂 resources
 - 📜 application.properties: arquivo de configurações do projeto
 - 📂 db/migration: pasta que contém arquivos sql para o flyway

📂 java/com/backend/interpret
 - 📂 config: pasta que contém classes de configuração
 - 📂 controller: pasta que contém classes que recebem requisições e enviam response.
 - 📂 dto: Data Transfer Object. Records apenas para transferência de dados.
 - 📂 enums: pasta que contém enums.
 - 📂 exceptions: pasta que contém exceções personalizadas.
 - 📂 model: pasta que possui entidades do banco de dados.
 - 📂 repository: pasta que contém classes que fazem operações no banco de dados: select, update, delete, insert.
 - 📂 service: possui somente a lógica da aplicação.


# Vídeos e referências 📽️
- [Como criar um CRUD com Spring boot.](https://www.youtube.com/live/tP6wtEaCnSI?feature=shared)
- [Como colocar Swagger em uma aplicação.](https://www.baeldung.com/spring-rest-openapi-documentation)
- [Spring Data JPA - Anotações OneToOne, OneToMany e ManyToMany.](https://youtu.be/2fvUrpYG95w)
- [Artigo - Spring Data JPA e Hibernate: OneToOne, OneToMany e ManyToMany](https://salithachathuranga94.medium.com/object-relational-mapping-with-spring-boot-jpa-and-hibernate-18cdfc51b4f0)
- [Como tratar exceções com Spring Boot: @ExceptionHandler e @ControllerAdvice](https://youtu.be/GmbK-O3v3Gg)
- [Como enviar e-mails com Spring](https://www.baeldung.com/spring-email)
- [Estrutura básica de um projeto Spring Boot](https://medium.com/@dharshanravindran8/understanding-the-basic-folder-structure-of-a-spring-boot-application-bedaaa0e6f3b)
