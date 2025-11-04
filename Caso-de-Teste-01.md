# Caso de Teste 01

## Informações Gerais

- **ID:** 01  
- **Título:** Registrar novo usuário com dados válidos  
- **Prioridade:** Alta  
- **Rastreabilidade:** US01  
- **Endpoint:** `/api/users/register`  

## Pré-Condições

- O serviço da API deve estar ativo  
- Nenhum usuário com o mesmo username deve existir  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/register` com os dados: <br>username: `"maria.silva"`<br>password: `"123456"` | A API retorna status 201 com a mensagem "Usuário registrado" |

## Pós-Condições

- O novo usuário `"maria.silva"` estará registrado na base de dados da aplicação
