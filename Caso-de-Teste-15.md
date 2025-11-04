# Caso de Teste 15

## Informações Gerais

- **ID:** 15  
- **Título:** Acessar informações de outro usuário  
- **Prioridade:** Alta  
- **Rastreabilidade:** US03  
- **Endpoint:** `/api/users/user`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- Um token válido de outro usuário estará disponível  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Fazer login com o usuário `"maria.silva"` e obter dados do usuário | Login realizado com sucesso |
| 2 | Enviar requisição GET para `/api/users/user` utilizando o token de outro usuário | A API retorna status 404 com a mensagem "Usuário não encontrado" |

## Pós-Condições

- Nenhum dado do usuário `"maria.silva"` é retornado
