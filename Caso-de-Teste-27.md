# Caso de Teste 27

## Informações Gerais

- **ID:** 27  
- **Título:** Acessar informação de destino específico da lista do usuário com autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US06  
- **Endpoint:** `/api/destinations/{id}`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- O usuário deve estar autenticado e possuir um token válido  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Token válido é gerado |
| 2 | Registrar um novo destino com os dados:<br><pre>{<br>  "name": "rio",<br>  "status": "wishlist",<br>  "details": "visitar copa",<br>  "date": "2025-12-04"<br>}</pre>utilizando o token | O destino `"rio"` é registrado com sucesso |
| 3 | Enviar requisição **GET** para `/api/destinations/{id}` utilizando o token e fornecendo o id do destino registrado | A API retorna **status 200** com os **detalhes do destino** |

## Pós-Condições

- As informações do destino `"rio"` estarão disponíveis para consulta pelo usuário `"maria.silva"`.
