# Caso de Teste 28

## Informações Gerais

- **ID:** 28  
- **Título:** Acessar informação de destino inexistente da lista do usuário com autenticação válida  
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
| 2 | Enviar requisição **GET** para `/api/destinations/{id}` utilizando o token e fornecendo um id inexistente | A API retorna **status 404** com a mensagem **"Destino não encontrado"** |

## Pós-Condições

- Nenhum destino é retornado para o usuário `"maria.silva"` para o id informado.
