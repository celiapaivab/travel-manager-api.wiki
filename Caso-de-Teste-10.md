# Caso de Teste 10

## Informações Gerais

- **ID:** 10  
- **Título:** Fazer login de usuário com nome ausente  
- **Prioridade:** Alta  
- **Rastreabilidade:** US02  
- **Endpoint:** `/api/users/login`  

## Pré-Condições

- O serviço da API deve estar ativo  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/login` com os dados: <br>username: `""`<br>password: `"123456"` | A API retorna status 400 com a mensagem "Campos obrigatórios ausentes" |

## Pós-Condições

- Nenhuma sessão de usuário será criada