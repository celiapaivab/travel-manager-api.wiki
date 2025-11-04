# Caso de Teste 05

## Informações Gerais

- **ID:** 05  
- **Título:** Registrar novo usuário com senha ausente  
- **Prioridade:** Alta  
- **Rastreabilidade:** US01  
- **Endpoint:** `/api/users/register`  

## Pré-Condições

- O serviço da API deve estar ativo  
- Nenhum usuário com o mesmo username deve existir  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/register` com os dados: <br>username: `"maria.silva"`<br>password: `""` | A API retorna status 400 com a mensagem "Campos obrigatórios ausentes ou inválidos" |

## Pós-Condições

- Nenhum usuário com senha ausente será registrado na base de dados
