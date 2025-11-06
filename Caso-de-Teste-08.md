# Caso de Teste 08

## Informações Gerais

- **ID:** 08  
- **Título:** Fazer login de usuário com nome inválido  
- **Prioridade:** Alta  
- **Rastreabilidade:** US02  
- **Endpoint:** `/api/users/login`  

## Pré-Condições

- O serviço da API deve estar ativo  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/login` com os dados: <br>username: `"invalid_name"`<br>password: `"123456"` | A API retorna status 401 com a mensagem "Usuário ou senha inválidos" |

## Pós-Condições

- Nenhuma sessão de usuário será criada
