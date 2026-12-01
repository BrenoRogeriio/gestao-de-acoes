# Aula 15 — Cobertura extra de ramos do backend

## Medição global

A referência é o commit `1e9aeaaa5804930aece7187a488b49c820c8e9da`, com 263 testes aprovados. Os contadores são os elementos `counter` diretamente sob `report` em `target/site/jacoco/jacoco.xml`, gerado pelo JaCoCo 0.8.15. Cada fração indica itens cobertos sobre o total do backend.

| Contador | Entrega anterior | Com os testes adicionais | Ganho |
|---|---:|---:|---:|
| BRANCH | 354/420 (84,29%) | 383/420 (91,19%) | 29 ramos |
| LINE | 1063/1121 (94,83%) | 1077/1121 (96,07%) | 14 linhas |
| INSTRUCTION | 5320/5717 (93,06%) | 5369/5717 (93,91%) | 49 instruções |

A meta exigia cobrir pelo menos 24 dos 66 ramos descobertos. A auditoria das linhas com `mb > 0` identificou 34 nos quatro componentes abaixo. Os testes cobriram 29 deles. Restam 37 ramos descobertos no backend.

| Componente | Ramos descobertos antes | Ramos descobertos depois |
|---|---:|---:|
| CarteiraService | 12 | 3 |
| AcaoService | 9 | 1 |
| AdministradorInicializador | 8 | 0 |
| CorretoraService | 5 | 1 |

## Cenários acrescentados

Foram adicionados 17 métodos de teste JUnit 5, que o Surefire executa como 25 casos ao contar cada entrada dos testes parametrizados. Os testes usam os serviços reais e simulam as dependências de persistência e os provedores externos com Mockito.

| Suíte | Novos casos | Comportamentos verificados |
|---|---:|---|
| CarteiraFinanceiroServiceTest | 2 | Uma recompra após liquidação usa a quantidade e o preço da nova operação. No resumo em BRL com duas posições e uma cotação ausente, o investido e o realizado continuam disponíveis. O valor atual, o resultado não realizado, a rentabilidade e o resultado total ficam ausentes. |
| CarteiraServiceTest | 6 | Repetir uma venda com preço numericamente igual em outra escala evita um segundo débito. Mudar apenas a ação, a corretora ou o preço ao reutilizar a chave impede a compra. A duplicidade na gravação produz erro de negócio. Uma falha de integridade sem chave propaga a exceção original. Ambos os erros impedem a gravação da posição. |
| AcaoServiceTest | 7 | Verifica o diagnóstico e a ausência de gravação em cinco situações envolvendo lista de resultados ausente, primeiro item nulo, HTTP 404, ticker ausente e moeda ausente. Para Brapi e Twelve Data, verifica que uma cotação válida sem timestamp recebe um horário UTC dentro do intervalo da chamada. O caso Twelve Data inclui código de sucesso no corpo. |
| CorretoraServiceTest | 3 | Cadastro com tipo CVM omitido ou singular usa a razão social quando o nome fantasia está em branco. Um HTTP 404 do ViaCEP informa que o CEP inexiste e impede a gravação. |
| AdministradorInicializadorTest | 7 | Cinco senhas falham individualmente por falta de maiúscula, minúscula, dígito ou símbolo, ou por conter espaço. Configurar somente a senha também impede o acesso ao repositório. Se a gravação falha e a conta segue ausente, o inicializador propaga a exceção original. |

O cenário de duplicidade da carteira simula uma colisão de chave. Em `CarteiraService.salvarTransacao`, a classificação usa a presença da chave e o tipo genérico `DataIntegrityViolationException`. Uma violação de outra restrição ao gravar com chave também poderia receber o diagnóstico de chave reutilizada.

## Validação

- **Testes direcionados.** As cinco classes alteradas executaram 138 casos, todos aprovados.
- **Primeiro build completo.** `.\mvnw.cmd clean verify` passou com BRANCH e LINE em `0.80`. O Surefire registrou 288 testes aprovados, incluindo os 17 de `PostgresTestcontainersIntegrationTest`. O JaCoCo aprovou o portão.
- **Build com o novo portão.** Após medir 91,19% de BRANCH, o `pom.xml` passou a exigir `0.90` de BRANCH e `0.80` de LINE no bundle. A segunda execução de `.\mvnw.cmd clean verify` reproduziu os três contadores da tabela. O Maven encerrou com `BUILD SUCCESS` e o JaCoCo confirmou `All coverage checks have been met.` Os 288 testes passaram novamente, incluindo os 17 do PostgreSQL, com zero falhas, erros e casos ignorados.
- **OpenSpec.** A validação estrita aprovou a change e as seis especificações vigentes.
- **Isolamento.** A suíte utilizou o perfil de testes com H2 em memória e PostgreSQL 17 em Testcontainers. Os novos cenários de integração com provedores utilizam respostas simuladas.
