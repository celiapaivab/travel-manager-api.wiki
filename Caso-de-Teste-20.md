# Caso de Teste 20

## Informações Gerais

- **ID:** 20  
- **Título:** Registrar informações de um novo destino com o dado obrigatório nome inválido  
- **Prioridade:** Alta  
- **Rastreabilidade:** US04  
- **Endpoint:** `/api/destinations`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- O usuário deve estar autenticado e possuir um token válido  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Token válido é gerado |
| 2 | Enviar requisição **POST** para `/api/destinations` com os dados:<br><pre>{<br>  "name": "",<br>  "status": "wishlist",<br>  "details": "visitar copa",<br>  "date": "2025-12-04"<br>}</pre>utilizando o token | A API retorna **status 400** com a mensagem **"Nome ou status ausente ou inválido"** |

## Pós-Condições

- Nenhum destino é criado para o usuário `"maria.silva"`.
