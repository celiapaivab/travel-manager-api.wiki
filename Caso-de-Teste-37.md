# Caso de Teste 37

## Informações Gerais

- **ID:** 37  
- **Título:** Atualizar informações do destino da lista do usuário sem autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US07  
- **Endpoint:** `/api/destinations/{id}`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Login realizado com sucesso |
| 2 | Registrar um novo destino com os dados:<br><pre>{<br>  "name": "rio",<br>  "status": "wishlist",<br>  "details": "visitar copa",<br>  "date": "2025-12-04"<br>}</pre>utilizando o token | O destino `"rio"` é registrado com sucesso |
| 3 | Enviar requisição **PUT** para `/api/destinations/{id}` com os dados:<br><pre>{<br>  "name": "rio",<br>  "status": "planning",<br>  "details": "visitar copa",<br>  "date": "2025-12-24"<br>}</pre>**sem fornecer token** | A API retorna **status 401** com a mensagem **"Token não fornecido"** |

## Pós-Condições

- Nenhuma alteração é realizada no destino `"rio"`.
