# Caso de Teste 04

## Informações Gerais

- **ID:** 04  
- **Título:** Registrar novo usuário com username ausente  
- **Prioridade:** Alta  
- **Rastreabilidade:** US01  
- **Endpoint:** `/api/users/register`  

## Pré-Condições

- O serviço da API deve estar ativo  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/register` com os dados: <br>username: `""`<br>password: `"123456"` | A API retorna status 400 com a mensagem "Campos obrigatórios ausentes ou inválidos" |

## Pós-Condições

- Nenhum usuário com username ausente será registrado na base de dados
