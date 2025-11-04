# Caso de Teste 11

## Informações Gerais

- **ID:** 11  
- **Título:** Fazer login de usuário com senha ausente  
- **Prioridade:** Alta  
- **Rastreabilidade:** US02  
- **Endpoint:** `/api/users/login`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar requisição POST para `/api/users/login` com os dados: <br>username: `"maria.silva"`<br>password: `""` | A API retorna status 400 com a mensagem "Campos obrigatórios ausentes" |

## Pós-Condições

- Nenhuma sessão de usuário será criada