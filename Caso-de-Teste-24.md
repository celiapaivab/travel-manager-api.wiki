# Caso de Teste 24

## Informações Gerais

- **ID:** 24  
- **Título:** Acessar lista de destinos do usuário com autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US05  
- **Endpoint:** `/api/destinations`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- O usuário deve estar autenticado e possuir um token válido  
- Destinos já estão registrados para o usuário  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Token válido é gerado |
| 2 | Enviar requisição **GET** para `/api/destinations` utilizando o token | A API retorna **status 200** com a **lista de destinos** do usuário |

## Pós-Condições

- Nenhuma alteração é feita nos destinos do usuário.
