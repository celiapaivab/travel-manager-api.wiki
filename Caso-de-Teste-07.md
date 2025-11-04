# Caso de Teste 07

## Informações Gerais

- **ID:** 07  
- **Título:** Fazer login de usuário com credenciais válidas  
- **Prioridade:** Alta  
- **Rastreabilidade:** US02  
- **Endpoint:** `/api/users/login`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/login` com os dados: <br>username: `"maria.silva"`<br>password: `"123456"` | A API retorna status 200 com a mensagem "Login bem-sucedido" |

## Pós-Condições

- O usuário `"maria.silva"` estará autenticado no sistema
