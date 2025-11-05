# Caso de Teste 06

## Informações Gerais

- **ID:** 06  
- **Título:** Registrar novo usuário já existente  
- **Prioridade:** Alta  
- **Rastreabilidade:** US01  
- **Endpoint:** `/api/users/register`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"celia.bruno"` já deve estar registrado  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/register` com os dados: <br>username: `"celia.bruno"`<br>password: `"123456"` | A API retorna status 409 com a mensagem "Nome de usuário já cadastrado" |

## Pós-Condições

- Nenhum novo usuário será registrado, pois o username `"celia.bruno"` já existe
