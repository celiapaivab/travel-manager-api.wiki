# Caso de Teste 25

## Informações Gerais

- **ID:** 25  
- **Título:** Acessar lista de destinos do usuário sem autenticação válida  
- **Prioridade:** Alta  
- **Rastreabilidade:** US05  
- **Endpoint:** `/api/destinations`  

## Pré-Condições

- O serviço da API deve estar ativo  
- O usuário `"maria.silva"` deve estar registrado com a senha `"123456"`  
- Nenhum token de autenticação é fornecido  
- Destinos já estão registrados para o usuário  

## Passos do Caso de Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Fazer login com o usuário:<br>username: `"maria.silva"`<br>password: `"123456"` | Login realizado com sucesso |
| 2 | Enviar requisição **GET** para `/api/destinations` sem token fornecido | A API retorna **status 401** com a mensagem **"Token não fornecido"** |

## Pós-Condições

- Nenhuma alteração é feita nos destinos do usuário.
