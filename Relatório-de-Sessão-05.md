# Missão 5 - Login de usuário não existente

* **Data e Hora do Início:** 06/11/25 - 16:44 
* **Nome do Testador:** Celia Bruno
* **Módulo:** Registro de Usuário

## Test Charter
  - **Explore** o endpoint de login  
  - **Com** heurística de teste de Nome inexistente  
  - **Para descobrir** como o sistema responde ao tentar logar com um usuário que não existe.

## Tamanho da Sessão
5 minutos

## Notas*
- (I) Registrar usuário: `{
    "username": "maria.silva",
    "password": "123456"
}`
- (I) Tentar fazer login com usuário inexistente: `{
  "username": "maria.souza",
  "password": "123456"
}`
- (I) Mensagem de erro correta: `{
    "message": "Usuário ou senha inválidos"
}`
- (I) Endpoint da API funcionou de maneira esperada.

## Defeitos
- Não identificado.

## Perguntas
- O sistema diferencia mensagens de erro entre “usuário inexistente” e “senha incorreta”?
