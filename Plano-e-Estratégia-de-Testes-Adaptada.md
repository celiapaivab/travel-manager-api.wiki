# Plano e Estratégia de Testes Adaptada

Baseado na ISO-29119-3.  
Material extraído do curso **Liderança em Testes de Software** com **Júlio de Lima**.  
Saiba mais em [www.juliodelima.com.br](https://www.juliodelima.com.br).

## 1. Épico e Estimativa Geral de Esforço em Testes

**Gerenciar destinos de viagem**  
Garantir que todos os endpoints da API funcionem corretamente, respeitando regras de negócio, status codes e estrutura de resposta.  
**Esforço estimado:** XX horas (incluindo automação e revisão de relatórios)

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|--------|------------|---------|
| [US01](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us01---registro-de-usuário) | Como usuário, quero me registrar. |  |
| [US02](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us02---login-de-usuário) | Como usuário, quero fazer login. |  |
| [US03](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us03---acesso-a-informações-do-usuário) | Como usuário, quero acessar minhas informações. |  |
| [US04](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us04---registro-de-destinos) | Como usuário, quero adicionar destinos à lista de desejos. |  |
| [US05](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us05---listar-destinos-do-usuário) | Como usuário, quero acessar todos os destinos na minha lista. |  |
| [US06](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us06---acessar-destino-específico) | Como usuário, quero buscar detalhes de um destino específico na minha lista. |  |
| [US07](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us07---atualizar-destino) | Como usuário, quero atualizar as informações dos destinos na minha lista. |  |
| [US08](https://github.com/celiapaivab/travel-manager-api/wiki/Casos-de-Teste-por-User-Story#us08---deletar-destino) | Como usuário, quero deletar um destino específico da minha lista. |  |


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

| ID | Condição | Resultado Esperado | Camada |
|----|----------|------------------|--------|
|    |          |                  |        |

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|------------|--------|
|      |      |            |        |

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|----|---------|--------|
|    |         |        |
