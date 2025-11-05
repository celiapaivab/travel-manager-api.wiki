# Caso de Teste 15

## Informações Gerais

- **ID:** 15  
- **Título:** Acessar informações de usuário com token expirado
- **Prioridade:** Alta  
- **Rastreabilidade:** US03  
- **Endpoint:** `/api/users/user`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- Um token expirado do usuário "maria.silva" deve estar disponível

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Obter um token expirado do usuário "maria.silva" | Token expirado disponível |
| 2 | Enviar requisição GET para /api/users/user utilizando o token expirado | A API retorna status 404 com a mensagem "Usuário não encontrado" |

## Pós-Condições

- Nenhum dado do usuário `"maria.silva"` é retornado
