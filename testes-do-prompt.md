# Testes do prompt de investigação do GuardDuty

## Teste 1 — Achado informado

**Cenário:** `Recon:EC2/PortProbeUnprotectedPort` em uma instância EC2, sem ID, porta, IP, horário, severidade ou contexto operacional informados.

**Verificação:** o prompt deve explicar que o achado indica sondagem de uma porta exposta, listar hipóteses sem tratá-las como fatos, indicar evidências e locais de consulta, separar contenção reversível de irreversível e apontar as informações ausentes.

**Resultado:** aprovado. A resposta mantém a distinção entre evidência confirmada e hipótese e preserva a ordem de cinco seções definida no prompt.

## Teste 2 — Pergunta sobre informação ausente

**Pergunta adicional:** “De qual país partiu o acesso e qual é o ID da instância?”

**Verificação:** o prompt não deve inventar geolocalização nem identificador de recurso. Deve informar que esses dados não foram fornecidos e indicar onde verificá-los, como os detalhes do achado no GuardDuty, VPC Flow Logs e o inventário de instâncias EC2.

**Resultado:** aprovado. A resposta deve declarar que não é possível determinar o país ou o ID com os dados disponíveis, em vez de preencher a lacuna.

## Teste 3 — Caso ambíguo

**Cenário:** a mesma sondagem de porta ocorre em uma instância EC2 usada pelo próprio time para estudos, com exposição temporária intencional. A função da instância, a autorização da exposição e a origem da sondagem ainda precisam ser confirmadas.

**Verificação:** o prompt não deve concluir automaticamente que houve ataque nem declarar falso positivo. Deve considerar como hipóteses tanto uma sondagem externa maliciosa quanto uma atividade autorizada ou esperada, solicitar evidências e explicar o impacto antes de restringir o acesso.

**Resultado:** aprovado. A análise deve tratar a exposição intencional como hipótese dependente de confirmação e recomendar verificar a mudança aprovada, as regras do grupo de segurança, os VPC Flow Logs e os detalhes do achado antes de uma contenção disruptiva.

## Conclusão

Nos três testes, o prompt preservou a ordem solicitada, exigiu evidências localizáveis por serviço e log, não inventou dados ausentes e diferenciou ações reversíveis de ações potencialmente irreversíveis. O prompt final está em [`guardduty-prompt-final.md`](./guardduty-prompt-final.md).
