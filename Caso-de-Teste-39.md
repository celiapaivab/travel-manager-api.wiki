# Caso de Teste 39

## Informações Gerais

- **ID:** 39  
- **Título:** Deletar um destino da lista do usuário com autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US08  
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
| 3 | Enviar requisição **DELETE** para `/api/destinations/{id}` fornecendo o id do destino e utilizando o token válido | A API retorna **status 200** com a mensagem **"Destino removido com sucesso"** |

## Pós-Condições

- O destino `"rio"` não estará mais disponível na lista de destinos do usuário `"maria.silva"`.
