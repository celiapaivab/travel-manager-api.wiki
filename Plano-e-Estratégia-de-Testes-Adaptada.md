# Plano e Estratégia de Testes Adaptada

Baseado na ISO-29119-3.  
Material extraído do curso **Liderança em Testes de Software** com **Júlio de Lima**.  
Saiba mais em [www.juliodelima.com.br](https://www.juliodelima.com.br).

## 1. Épico e Estimativa Geral de Esforço em Testes

**Gerenciar destinos de viagem**  
Garantir que todos os endpoints da API funcionem corretamente, respeitando regras de negócio, status codes e estrutura de resposta.  
**Esforço estimado:** 30 horas (incluindo automação e revisão de relatórios)

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço Estimado |
|--------|------------|-----------------|
| [US01](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us01---registro-de-usuário) | Como usuário, quero me registrar. | 4h |
| [US02](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us02---login-de-usuário) | Como usuário, quero fazer login. | 4h |
| [US03](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us03---acesso-a-informações-do-usuário) | Como usuário, quero acessar minhas informações. | 3h |
| [US04](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us04---registro-de-destinos) | Como usuário, quero adicionar destinos à lista de desejos. | 5h |
| [US05](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us05---listar-destinos-do-usuário) | Como usuário, quero acessar todos os destinos na minha lista. | 3h |
| [US06](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us06---acessar-destino-específico) | Como usuário, quero buscar detalhes de um destino específico na minha lista. | 5h |
| [US07](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us07---atualizar-destino) | Como usuário, quero atualizar as informações dos destinos na minha lista. | 3h |
| [US08](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us08---deletar-destino) | Como usuário, quero deletar um destino específico da minha lista. | 3h |



---

## 3. Condições de Teste e Camadas

### US01: Como usuário, quero me registrar.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT01 | O usuário poderá se cadastrar inserindo dados válidos. | 201 Usuário registrado | API |
| CT02 | O usuário não poderá se cadastrar inserindo dados inválidos. | 400 Campos obrigatórios ausentes ou inválidos | API |
| CT03 | O usuário não poderá se cadastrar com campos obrigatórios ausentes. | 400 Campos obrigatórios ausentes ou inválidos | API |
| CT04 | O usuário não poderá se cadastrar com nome de usuário já cadastrado. | 409 Nome de usuário já cadastrado | API |

### US02: Como usuário, quero fazer login.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT05 | O usuário poderá fazer login com credenciais válidas. | 200 Login bem-sucedido | API |
| CT06 | O usuário não poderá fazer login com credenciais inválidas. | 401 Usuário ou senha inválidos | API |
| CT07 | O usuário não poderá fazer login com campos obrigatórios ausentes. | 400 Campos obrigatórios ausentes | API |

### US03: Como usuário, quero acessar minhas informações.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT08 | O usuário poderá acessar suas informações com autenticação válida. | 200 Dados do usuário | API |
| CT09 | O usuário não poderá acessar suas informações sem autenticação válida. | 401 Token não fornecido | API |
| CT10 | O usuário não poderá acessar suas informações com autenticação inválida. | 403 Token inválido | API |
| CT11 | O usuário não poderá acessar informações de outro usuário. | 404 Usuário não encontrado | API |

### US04: Como usuário, quero adicionar destinos à lista de desejos.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT12 | O usuário poderá registrar um destino com dados válidos. | 201 Destino criado | API |
| CT13 | O usuário não poderá registrar um destino com campos obrigatórios ausentes. | 400 Nome ou status ausente ou inválido | API |
| CT14 | O usuário não poderá registrar um destino com dados inválidos. | 400 Nome ou status ausente ou inválido | API |
| CT15 | O usuário não poderá registrar um destino sem autenticação válida. | 401 Token não fornecido | API |
| CT16 | O usuário não poderá registrar um destino com autenticação inválida. | 403 Token inválido | API |

### US05: Como usuário, quero acessar todos os destinos na minha lista.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT17 | O usuário poderá acessar sua lista de destinos com dados e autenticação válida. | 200 Lista de destinos | API |
| CT18 | O usuário não poderá acessar sua lista de destinos sem autenticação válida. | 401 Token não fornecido | API |
| CT19 | O usuário não poderá acessar sua lista de destinos com autenticação inválida. | 403 Token inválido | API |

### US06: Como usuário, quero buscar detalhes de um destino específico na minha lista.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT20 | O usuário poderá acessar as informações do destino com dados e autenticação válida. | 200 Detalhes do destino | API |
| CT21 | O usuário não poderá acessar informações de destinos inexistentes. | 404 Destino não encontrado | API |
| CT22 | O usuário não poderá acessar informações do destino sem autenticação válida. | 401 Token não fornecido | API |
| CT23 | O usuário não poderá acessar informações do destino com autenticação inválida. | 403 Token inválido | API |

### US07: Como usuário, quero atualizar as informações dos destinos na minha lista.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT24 | O usuário poderá atualizar as informações do destino com dados e autenticação válida. | 200 Destino atualizado | API |
| CT25 | O usuário não poderá atualizar as informações do destino com status inválido. | 400 Status inválido | API |
| CT26 | O usuário não poderá atualizar informações de destino inexistentes. | 404 Destino não encontrado | API |
| CT27 | O usuário não poderá atualizar informações do destino sem autenticação válida. | 401 Token não fornecido | API |
| CT28 | O usuário não poderá atualizar informações do destino com autenticação inválida. | 403 Token inválido | API |

### US08: Como usuário, quero deletar um destino específico da minha lista.

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT29 | O usuário poderá deletar um destino com dados e autenticação válida. | 200 Destino removido com sucesso | API |
| CT30 | O usuário não poderá deletar um destino inexistente. | 404 Destino não encontrado | API |
| CT31 | O usuário não poderá deletar um destino sem autenticação válida. | 401 Token não fornecido | API |
| CT32 | O usuário não poderá deletar um destino com autenticação inválida. | 403 Token inválido | API |

---

## 4. Missões de Teste Exploratório

**[Missão 1 - Registro de usuário com strings longas](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-01)**

- **Explore** o endpoint de registro
- **Com** heurística de teste de Strings longas
- **Para descobrir** como o sistema lida com usernames e senhas contendo dados inválidos.

**[Missão 2 - Registro de usuário com caracteres asiáticos](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-02)**

- **Explore** o endpoint de registro
-  **Com** heurística de teste de Caracteres asiáticos
- **Para descobrir** como o sistema lida com usernames e senhas contendo dados inválidos.

**[Missão 3 - Registro de usuário com caracteres especiais](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-03)**

- **Explore** o endpoint de registro
- **Com** heurística de teste de Caracteres especiais
- **Para descobrir** como o sistema lida com usernames e senhas contendo dados inválidos.

**[Missão 4 - Registro de usuário com números](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-04)**

- **Explore** o endpoint de login  
- **Com** heurística de teste de Entrada Numérica
- **Para descobrir** como o sistema lida com usernames e senhas contendo apenas números

**[Missão 5 - Login de usuário não existente](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-05)**

- **Explore** o endpoint de login
- **Com** heurística de teste de Nome inexistente
- **Para descobrir** como o sistema responde ao tentar logar com um usuário que não existe.

**[Missão 6 - Funcionamento CRUD de destinos](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-06)**

- **Explore** todos os endpoints de destinos (POST, GET, PUT, DELETE)
- **Com** heurística de teste do tipo CRUD
- **Para descobrir** se cada endpoint responde corretamente apenas aos métodos esperados.

**[Missão 7 - Autenticação de endpoints](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-07)**

- **Explore** todos os endpoints protegidos com autenticação
- **Com** heurística de teste do tipo abordagem contrária
- **Para descobrir** se o sistema impede acesso sem token válido, com token inválido ou com token expirado.

**[Missão 8 - Criação de destino com status inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-08)**

- **Explore** o endpoint de registro de destino
- **Com** heurística de teste do tipo abordagem contrária
- **Para descobrir** como o sistema reage quando um destino é criado com status inválido.

**[Missão 9 - Edição de destino com com status inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-09)**

- **Explore** o endpoint de registro de destino
- **Com** heurística de teste do tipo abordagem contrária
- **Para descobrir** como o sistema reage ao tentar atualizar um destino com status inválido.

**[Missão 10 - Edição de destinos com campos ausentes](https://github.com/celiapaivab/travel-manager-api/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-10)**

- **Explore** o endpoint de edição de destino  
- **Com** heurística de teste do tipo abordagem contrária  
- **Para descobrir** como o sistema reage ao tentar atualizar um destino com campos da requisição ausentes.

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|-------|------------------|
| Performance | Smoke Test | Endpoint respondendo em até 3s no percentil 90, 5s máximo, sem falhas acima de 1%.|

> Observação: Os mesmos testes de performance foram aplicados a todos os endpoints da API, utilizando os mesmos stages e thresholds, garantindo consistência na avaliação do desempenho do sistema.

---

## 6. Automação de Testes

Todos os casos de teste foram automatizados.  

| ID  | Condição | Resultado Esperado | Camada |
|-----|----------|------------------|--------|
| 01 | [Registrar novo usuário com dados válidos](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-01) | 201 Usuário registrado | API |
| 02 | [Registrar novo usuário com username inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-02) | 400 Username inválido | API |
| 03 | [Registrar novo usuário com senha inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-03) | 400 Senha inválida | API |
| 04 | [Registrar novo usuário com username ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-04) | 400 Campos obrigatórios ausentes | API |
| 05 | [Registrar novo usuário com senha ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-05) | 400 Campos obrigatórios ausentes | API |
| 06 | [Registrar novo usuário já existente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-06) | 409 Nome de usuário já cadastrado | API |
| 07 | [Fazer login de usuário com credenciais válidas](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-07) | 200 Login bem-sucedido | API |
| 08 | [Fazer login de usuário com nome inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-08) | 401 Usuário ou senha inválidos | API |
| 09 | [Fazer login de usuário com senha inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-09) | 401 Usuário ou senha inválidos | API |
| 10 | [Fazer login de usuário com nome ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-10) | 400 Campos obrigatórios ausentes | API |
| 11 | [Fazer login de usuário com senha ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-11) | 400 Campos obrigatórios ausentes | API |
| 12 | [Acessar informações do usuário com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-12) | 200 Dados do usuário | API |
| 13 | [Acessar informações do usuário com autenticação ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-13) | 401 Token não fornecido | API |
| 14 | [Acessar informações do usuário com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-14) | 403 Token inválido | API |
| 15 | [Acessar informações de usuário com token expirado](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-15) | 403 Token inválido | API |
| 16 | [Registrar informações de um novo destino com dados válidos](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-16) | 201 Destino criado | API |
| 17 | [Registrar informações de um novo destino apenas com dados obrigatórios](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-17) | 201 Destino criado | API |
| 18 | [Registrar informações sem o dado obrigatório nome](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-18) | 400 Nome ausente | API |
| 19 | [Registrar informações sem o dado obrigatório status](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-19) | 400 Status ausente | API |
| 20 | [Registrar informações com dado obrigatório nome inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-20) | 400 Nome inválido | API |
| 21 | [Registrar informações com dado obrigatório status inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-21) | 400 Status inválido | API |
| 22 | [Registrar informações de um novo destino sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-22) | 401 Token não fornecido | API |
| 23 | [Registrar informações de um novo destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-23) | 403 Token inválido | API |
| 24 | [Acessar lista de destinos do usuário com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-24) | 200 Lista de destinos | API |
| 25 | [Acessar lista de destinos do usuário sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-25) | 401 Token não fornecido | API |
| 26 | [Acessar lista de destinos do usuário com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-26) | 403 Token inválido | API |
| 27 | [Acessar informação de destino específico com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-27) | 200 Detalhes do destino | API |
| 28 | [Acessar destino inexistente com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-28) | 404 Destino não encontrado | API |
| 29 | [Acessar destino com autenticação ausente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-29) | 401 Token não fornecido | API |
| 30 | [Acessar destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-30) | 403 Token inválido | API |
| 31 | [Atualizar nome do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-31) | 200 Destino atualizado | API |
| 32 | [Atualizar status do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-32) | 200 Destino atualizado | API |
| 33 | [Atualizar detalhes do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-33) | 200 Destino atualizado | API |
| 34 | [Atualizar data do destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-34) | 200 Destino atualizado | API |
| 35 | [Atualizar status com dado inválido](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-35) | 400 Status inválido | API |
| 36 | [Atualizar destino inexistente](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-36) | 404 Destino não encontrado | API |
| 37 | [Atualizar destino sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-37) | 401 Token não fornecido | API |
| 38 | [Atualizar destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-38) | 403 Token inválido | API |
| 39 | [Deletar destino com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-39) | 200 Destino removido com sucesso | API |
| 40 | [Deletar destino inexistente com autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-40) | 404 Destino não encontrado | API |
| 41 | [Deletar destino sem autenticação válida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-41) | 401 Token não fornecido | API |
| 42 | [Deletar destino com autenticação inválida](https://github.com/celiapaivab/travel-manager-api/wiki/Caso-de-Teste-42) | 403 Token inválido | API |

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
-- | -- | -- | --
Usuário válido ("username": "maria.silva", "password": "123456") | Entrada | QA | Criado
Token válido (usuário autenticado) | Configuração | QA | Disponível
Destino válido (name: "Rio de Janeiro", status: "wishlist",""details": "Visitar praia", "date": "2025-12-04") | Entrada | QA | Criado
Ambiente de testes (http://localhost:3000) | Configuração | QA | Ativo

---

## 8. Defeitos Conhecidos

| ID     | Defeito | Camada |
|--------|---------|--------|
| BUG-01 | [API permite registro de usuário com nome acima do limite esperado](https://github.com/celiapaivab/travel-manager-api/issues/4) | API |
| BUG-02 | [API permite registro de usuário com senha acima do limite esperado](https://github.com/celiapaivab/travel-manager-api/issues/5) | API |
| BUG-03 | [API permite registro de usuário com username e senha acima do limite esperado](https://github.com/celiapaivab/travel-manager-api/issues/6) | API |
| BUG-04 | [API permite registro de username com caracteres asiáticos](https://github.com/celiapaivab/travel-manager-api/issues/7) | API |
| BUG-05 | [API permite registro de senha com caracteres asiáticos](https://github.com/celiapaivab/travel-manager-api/issues/8) | API |
| BUG-06 | [API permite registro de username e senha com caracteres asiáticos](https://github.com/celiapaivab/travel-manager-api/issues/9) | API |
| BUG-07 | [API permite registro de username com caracteres especiais](https://github.com/celiapaivab/travel-manager-api/issues/10) | API |
| BUG-08 | [API permite registro de senha com caracteres especiais inválidos](https://github.com/celiapaivab/travel-manager-api/issues/11) | API |
| BUG-09 | [API permite registro de username e senha com caracteres especiais inválidos](https://github.com/celiapaivab/travel-manager-api/issues/12) | API |
| BUG-10 | [API não valida tipo de dado para username numérico](https://github.com/celiapaivab/travel-manager-api/issues/13) | API |
| BUG-11 | [API não valida tipo de dado para password numérico](https://github.com/celiapaivab/travel-manager-api/issues/14) | API |
| BUG-12 | [API não valida tipo de dado para username e password](https://github.com/celiapaivab/travel-manager-api/issues/15) | API |
| BUG-13 | [O servidor retorna 404 em vez de 405 ao trocar o método HTTP](https://github.com/celiapaivab/travel-manager-api/issues/16) | API |
| BUG-14 | [Atualização de destino aceita status vazio](https://github.com/celiapaivab/travel-manager-api/issues/17) | API |
| BUG-15 | [Atualização de destino sem campo "name"](https://github.com/celiapaivab/travel-manager-api/issues/18) | API |
| BUG-16 | [Atualização de destino sem campo "status"](https://github.com/celiapaivab/travel-manager-api/issues/19) | API |
| BUG-17 | [Atualização de destino sem campo "details"](https://github.com/celiapaivab/travel-manager-api/issues/20) | API |
| BUG-18 | [Atualização de destino sem campo "date"](https://github.com/celiapaivab/travel-manager-api/issues/21) | API |
