# Missão 8 - Criação de destino com status inválido

* **Data e Hora do Início:** 06/11/25 - 17:45 
* **Nome do Testador:** Celia Bruno
* **Módulo:** Registro de Destino

## Test Charter
  - **Explore** o endpoint de registro de destino  
  - **Com** heurística de teste do tipo abordagem contrária  
  - **Para descobrir** como o sistema reage quando um destino é criado com status inválido.

## Tamanho da Sessão
15 minutos

## Notas*
- (I) Testes realizados com status: `"done"`, `"planned"`, `"1234"`, `1234`, `False`, `[]`, `{}` → todas retornaram 400 - "message": "Status inválido"
- (I) Teste com status vazio `""` → retornou 400 - "message": "Nome e status são obrigatórios".
- (R) Se regras de status não forem implementadas corretamente, pode permitir criação de destinos com status incorreto.

## Defeitos
- Nenhum defeito encontrado.

## Perguntas
- Mensagem "Status inválido" é suficiente para todas as entradas inválidas ou deveria detalhar o valor rejeitado?
