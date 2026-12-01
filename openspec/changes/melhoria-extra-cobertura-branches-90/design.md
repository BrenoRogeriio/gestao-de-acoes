# Design

## Contexto

O JaCoCo 0.8.15 mede 420 decisões no backend. O Maven aplica os limites de LINE e BRANCH ao conjunto das classes. O perfil de testes usa H2 em memória e a suíte PostgreSQL fornece a própria conexão via Testcontainers.

## Decisões

- Comparar os contadores filhos diretos de `report` após cada build completo. A meta exige pelo menos 378 ramos cobertos com o denominador inicial.
- Reutilizar as fixtures JUnit e simular repositórios e clientes Feign. Verificar valores retornados ou enviados para gravação e a ausência de gravação nas rejeições.
- Distinguir resultados calculáveis de totais que dependem de uma cotação ausente. Verificar que repetir a venda com a mesma chave preserva a posição.
- Testar cada condição da política de senha isoladamente, com as demais condições satisfeitas.

## Riscos e verificação

Uma execução seletiva pode gerar um relatório parcial. A decisão sobre o portão usa exclusivamente o XML de um `clean verify` com a suíte inteira, incluindo os 17 casos PostgreSQL. O segundo build confirma o limite elevado.
