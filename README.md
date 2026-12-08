# Projeto Integrador - Backend

Backend de uma rede social desenvolvido como projeto integrador durante a formação em Desenvolvimento Java Web na Generation Brasil.

A aplicação trabalha com publicações contendo título, descrição, foto e data. O repositório também reúne a modelagem do banco de dados, scripts SQL, dicionário de dados e documentos de testes.

## Tecnologias e artefatos

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Banco de dados relacional
- SQL
- Modelagem conceitual e lógica

## Estrutura

```text
src/            Código-fonte do backend e testes
banco de dados/ Modelagens, scripts SQL e documentos de testes
```

## Endpoints de postagens

- `GET /postagens` - lista as postagens
- `GET /postagens/{id}` - consulta uma postagem pelo identificador
- `GET /postagens/titulo/{titulo}` - consulta postagens pelo título
- `POST /postagens` - cria uma postagem
- `PUT /postagens` - atualiza uma postagem
- `DELETE /postagens/{id}` - exclui uma postagem

## Configuração

As propriedades de conexão e do JPA ficam em `src/main/resources/application.properties`. Configure o banco de dados localmente, sem versionar credenciais reais.

## Contexto

Projeto de estudo voltado à prática de API REST, persistência de dados, modelagem de banco de dados e trabalho com requisitos de uma aplicação social.
