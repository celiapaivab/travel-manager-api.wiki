# Caso de Teste 42

## Informações Gerais

- **ID:** 42  
- **Título:** Deletar um destino da lista do usuário com autenticação inválida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US08  
- **Endpoint:** `/api/destinations/{id}`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Login realizado com sucesso |
| 2 | Registrar um novo destino com os dados:<br><pre>{<br>  "name": "rio",<br>  "status": "wishlist",<br>  "details": "visitar copa",<br>  "date": "2025-12-04"<br>}</pre>utilizando o token | O destino `"rio"` é registrado com sucesso |
| 3 | Enviar requisição **DELETE** para `/api/destinations/{id}` fornecendo o id do destino e utilizando **token inválido** | A API retorna **status 403** com a mensagem **"Token inválido"** |

## Pós-Condições

- Nenhuma alteração é realizada no destino `"rio"`.
