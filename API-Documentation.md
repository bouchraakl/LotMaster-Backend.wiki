## Table of Contents

- [Introduction](#introduction)
- [Endpoints](#endpoints)
  - [Veiculo](#veiculo)
  - [Modelo](#modelo)
  - [Marca](#marca)
  - [Condutor](#condutor)
  - [Movimentacao](#movimentacao)
  - [Configuracoes](#configuracoes)
- [Error Handling](#error-handling)
- [Examples](#examples)
- [Conclusion](#conclusion)

## Introduction

The Parking Management System API provides a comprehensive set of endpoints and functionality to manage parking operations efficiently. It serves as a bridge between your parking management system and external applications, allowing seamless integration and automation of parking-related processes. This API documentation will guide developers on how to interact with the API, outlining its purpose and main features.

### Purpose
The purpose of the Parking Management System API is to enable developers to interact with the parking management system programmatically. By integrating with the API, developers can create innovative solutions that enhance parking operations, improve user experience, and streamline administrative tasks.

## Modelo
### URL ENDPOINT

  ```shell
   http://localhost:8080/api/modelo 
  ```

### GET

- **Endpoint** 

  ```shell
    http://localhost:8080/api/modelo?id=1
  ```
- **Description**: Retrieves a specific modelo by its ID.

- **Query Params** 

   Parameter | Type | Description
   -- | -- | --
   id | int | The ID of the model

- **Success Response**

  ```shell
    HTTP/1.1 200 OK
   Content-Type: application/json
   {
    "id": 1,
    "cadastro": "2023-05-19T19:12:33.926351",
    "atualizacao": null,
    "ativo": false,
    "nome": "MODELO X",
    "marca": {
        "id": 1,
        "cadastro": "2023-05-19T19:12:29.813295",
        "atualizacao": null,
        "ativo": false,
        "nome": "MARCA X"
    }
   }
  ```








