# Caso de Teste 22

## Informações Gerais

- **ID:** 22  
- **Título:** Registrar informações de um novo destino sem autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US04  
- **Endpoint:** `/api/destinations`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Login é realizado com sucesso |
| 2 | Enviar requisição **POST** para `/api/destinations` com os dados:<br><pre>{<br>  "name": "rio",<br>  "status": "wishlist",<br>  "details": "visitar copa",<br>  "date": "2025-12-04"<br>}</pre>sem token de autenticação | A API retorna **status 401** com a mensagem **"Token não fornecido"** |

## Pós-Condições

- Nenhum destino é criado para o usuário `"maria.silva"`.
