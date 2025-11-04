# Caso de Teste 29

## Informações Gerais

- **ID:** 29  
- **Título:** Acessar informação de destino específico da lista do usuário sem autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US06  
- **Endpoint:** `/api/destinations/{id}`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- O usuário deve estar autenticado para registrar um destino  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Token válido é gerado |
| 2 | Registrar um novo destino com os dados:<br><pre>{<br>  "name": "rio",<br>  "status": "wishlist",<br>  "details": "visitar copa",<br>  "date": "2025-12-04"<br>}</pre>utilizando o token | O destino `"rio"` é registrado com sucesso |
| 3 | Enviar requisição **GET** para `/api/destinations/{id}` sem fornecer o token e usando o id do destino registrado | A API retorna **status 401** com a mensagem **"Token não fornecido"** |

## Pós-Condições

- As informações do destino `"rio"` não estarão disponíveis sem autenticação válida.
