# Casos de Teste por User Story

## US01 - Registro de Usuário

| ID | Endpoint | Título |
|----|---------|--------|
| 01 | POST /api/users/register | [Registrar novo usuário com dados válidos](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-01) |
| 02 | POST /api/users/register | [Registrar novo usuário com username inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-02) |
| 03 | POST /api/users/register | [Registrar novo usuário com senha inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-03) |
| 04 | POST /api/users/register | [Registrar novo usuário com username ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-04) |
| 05 | POST /api/users/register | [Registrar novo usuário com senha ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-05) |
| 06 | POST /api/users/register | [Registrar novo usuário já existente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-06) |

## US02 - Login de Usuário

| ID | Endpoint | Título |
|----|---------|--------|
| 07 | POST /api/users/login | [Fazer login de usuário com credenciais válidas](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-07) |
| 08 | POST /api/users/login | [Fazer login de usuário com nome inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-08) |
| 09 | POST /api/users/login | [Fazer login de usuário com senha inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-09) |
| 10 | POST /api/users/login | [Fazer login de usuário com nome ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-10) |
| 11 | POST /api/users/login | [Fazer login de usuário com senha ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-11) |

## US03 - Acesso a Informações do Usuário

| ID | Endpoint | Título |
|----|---------|--------|
| 12 | GET /api/users/user | [Acessar informações do usuário com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-12) |
| 13 | GET /api/users/user | [Acessar informações do usuário com autenticação ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-13) |
| 14 | GET /api/users/user | [Acessar informações do usuário com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-14) |
| 15 | GET /api/users/user | [Acessar informações de usuário com token expirado](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-15) |

## US04 - Registro de Destinos

| ID | Endpoint | Título |
|----|---------|--------|
| 16 | POST /api/destinations | [Registrar informações de um novo destino com dados válidos](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-16) |
| 17 | POST /api/destinations | [Registrar informações de um novo destino apenas com dados obrigatórios](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-17) |
| 18 | POST /api/destinations | [Registrar informações sem o dado obrigatório nome](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-18) |
| 19 | POST /api/destinations | [Registrar informações sem o dado obrigatório status](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-19) |
| 20 | POST /api/destinations | [Registrar informações com dado obrigatório nome inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-20) |
| 21 | POST /api/destinations | [Registrar informações com dado obrigatório status inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-21) |
| 22 | POST /api/destinations | [Registrar informações de um novo destino sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-22) |
| 23 | POST /api/destinations | [Registrar informações de um novo destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-23) |

## US05 - Listar Destinos do Usuário

| ID | Endpoint | Título |
|----|---------|--------|
| 24 | GET /api/destinations | [Acessar lista de destinos do usuário com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-24) |
| 25 | GET /api/destinations | [Acessar lista de destinos do usuário sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-25) |
| 26 | GET /api/destinations | [Acessar lista de destinos do usuário com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-26) |

## US06 - Acessar Destino Específico

| ID | Endpoint | Título |
|----|---------|--------|
| 27 | GET /api/destinations/{id} | [Acessar informação de destino específico com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-27) |
| 28 | GET /api/destinations/{id} | [Acessar destino inexistente com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-28) |
| 29 | GET /api/destinations/{id} | [Acessar destino com autenticação ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-29) |
| 30 | GET /api/destinations/{id} | [Acessar destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-30) |

## US07 - Atualizar Destino

| ID | Endpoint | Título |
|----|---------|--------|
| 31 | PUT /api/destinations/{id} | [Atualizar nome do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-31) |
| 32 | PUT /api/destinations/{id} | [Atualizar status do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-32) |
| 33 | PUT /api/destinations/{id} | [Atualizar detalhes do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-33) |
| 34 | PUT /api/destinations/{id} | [Atualizar data do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-34) |
| 35 | PUT /api/destinations/{id} | [Atualizar status com dado inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-35) |
| 36 | PUT /api/destinations/{id} | [Atualizar destino inexistente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-36) |
| 37 | PUT /api/destinations/{id} | [Atualizar destino sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-37) |
| 38 | PUT /api/destinations/{id} | [Atualizar destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-38) |

## US08 - Deletar Destino

| ID | Endpoint | Título |
|----|---------|--------|
| 39 | DELETE /api/destinations/{id} | [Deletar destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-39) |
| 40 | DELETE /api/destinations/{id} | [Deletar destino inexistente com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-40) |
| 41 | DELETE /api/destinations/{id} | [Deletar destino sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-41) |
| 42 | DELETE /api/destinations/{id} | [Deletar destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-42) |
