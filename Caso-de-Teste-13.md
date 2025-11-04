# Caso de Teste 13

## Informações Gerais

- **ID:** 13  
- **Título:** Acessar informações do usuário com autenticação ausente  
- **Prioridade:** Alta  
- **Rastreabilidade:** US03  
- **Endpoint:** `/api/users/user`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- O token de autenticação não será fornecido  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Fazer login com o usuário: <br>username: `"maria.silva"`<br>password: `"123456"` | Token de autenticação não é fornecido |
| 2 | Enviar requisição GET para `/api/users/user` sem token | A API retorna status 401 com a mensagem "Token não fornecido" |

## Pós-Condições

- Nenhum dado do usuário é retornado
