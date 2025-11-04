# Caso de Teste 26

## Informações Gerais

- **ID:** 26  
- **Título:** Acessar lista de destinos do usuário com autenticação inválida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US05  
- **Endpoint:** `/api/destinations`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- Um token inválido é fornecido  
- Destinos já estão registrados para o usuário  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Login é realizado com sucesso |
| 2 | Enviar requisição **GET** para `/api/destinations` utilizando um token inválido | A API retorna **status 403** com a mensagem **"Token inválido"** |

## Pós-Condições

- Nenhuma alteração é feita nos destinos do usuário.
