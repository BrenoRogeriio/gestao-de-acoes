# Proposta

## Motivação

O relatório da entrega acadêmica cobre 354 de 420 ramos. Cobrir mais 24 decisões com resultados observáveis permite exigir 90% no build.

## Alterações

- Exercitar recompras, idempotência, resumos financeiros incompletos e falhas de gravação pelos serviços da carteira.
- Simular cotações e cadastros externos com dados opcionais, inválidos ou ausentes.
- Exercitar as condições de criação do administrador inicial com dependências locais de teste.
- Medir o pacote inteiro em um build limpo. Elevar o portão de BRANCH somente após a medição e repetir o build.

## Capacidades

Os testes verificam os contratos vigentes da carteira, dos cadastros e da autenticação. A mudança é de verificação do backend e dispensa delta de especificação funcional.

## Impacto

O escopo abrange a suíte JUnit, o portão Maven condicionado ao resultado e o relatório da aula. Os serviços, a API, as regras financeiras e o esquema do banco preservam os contratos publicados.
