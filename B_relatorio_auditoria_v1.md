# Auditoria Rigorosa — Pesquisa inicial v1 (Codex, assistente 1)

Auditor: Gemini (assistente 2)

Objeto auditado: Pesquisa inicial v1 — atores da consulta pública do PJe/TRF1 (31/10/2026)

Critérios: Falhas reais substantivas de método, coerência, rastreabilidade ou precisão conceitual; distinção entre hipóteses rotuladas com rigor e falhas reais; vedação de invenção de fontes ou consultas não realizadas.

## O que está bem encaminhado (hipóteses e cautelas legítimas)

Antes de apontar as falhas, vale registrar o que não constitui erro substantivo na v1:

- Delimitação prudente do escopo e ausência de acesso a dados sigilosos: restringir a consulta pública de 2º grau com número conhecido e declarar expressamente que não houve acesso a autos reais, dados privados ou ambiente autenticado é coerente com uma fase exploratória.
- Cautela quanto a interações de bastidor: tratar unidade judiciária, autoridade judicial competente, gestão e operação de TI do TRF1 e CNJ como hipóteses operacionais ou papéis estruturais sem presumir disparo síncrono a cada busca está corretamente qualificado como hipótese a investigar.
- Alerta sobre a divergência numérica (19 vs. 20 dígitos) e bloqueio HTTP 403 em S5: apontar discrepância entre S2 e S4 e registrar que o portal de atos retornou HTTP 403 sem confirmar vigência consolidada são cautelas legítimas de registro de evidência.

## Falhas substantivas identificadas

### A1 — Fonte citada no inventário sem correspondência na seção de fontes

- Trecho: `Atendimento de suporte ao PJe | Orientação diante de dificuldade de uso ou falha técnica | Canal de atendimento indicado em S6` (e, em paralelo, a presença de `S7 — TRF1: serviço de relatório de indisponibilidade...` na lista de fontes sem uso explícito no inventário).
- Justificativa: O inventário remete o papel Atendimento de suporte ao PJe a `S6`, enquanto a lista de fontes apresenta `S6` como notícia de dicas de uso/rotina do PJe e lista `S7` (relatório de indisponibilidade), sem demonstrar que `S6` fundamenta o canal de suporte indicado nem integrar `S7` onde a indisponibilidade de sistema é tratada. Isso enfraquece a rastreabilidade documental alegada na própria tabela.
- Correção: Verificar o conteúdo efetivo de `S6` e `S7`; vincular o papel de suporte/indisponibilidade apenas à fonte que realmente o sustenta ou reclassificar o canal como hipótese pendente de confirmação documental.

### A2 — Mistura de sistemas/interfaces e atores organizacionais sob a mesma categoria de "atores" sem critério explícito

- Trecho: `Portal institucional do TRF1 | Sistema de orientação e encaminhamento ao canal correto` e `Consulta pública do PJe de segundo grau | Sistema que recebe a pesquisa e apresenta a resposta pública`, lado a lado com `Pessoa usuária`, `Advogado ou representante`, `Unidade judiciária responsável pelo processo`, `Autoridade judicial competente`, `Gestão e operação de TI do TRF1`, `Atendimento de suporte ao PJe` e `CNJ`.
- Justificativa: Tratar interfaces/sistemas de software e atores humanos/institucionais como itens equivalentes na mesma lista de "atores", sem explicitar o critério de modelagem (por exemplo, atores de negócio/institucionais vs. sistemas/interfaces de apoio), gera ambiguidade na leitura das relações e na futura matriz RACI (já que sistemas não assumem responsabilidade organizacional da mesma natureza que unidades ou gestores).
- Correção: Separar explicitamente atores humanos/institucionais e sistemas/interfaces de suporte, definindo com clareza o papel de cada grupo antes de construir o mapa final ou a matriz RACI.

### A3 — Rótulo "Usuário de referência do estudo" usado como situação de evidência empírica

- Trecho: `Pessoa usuária | Demandante que informa o número, pesquisa e interpreta o resultado | Usuário de referência do estudo`
- Justificativa: A coluna Situação da evidência deveria indicar o grau de respaldo empírico ou documental do item, mas para Pessoa usuária preenche um papel analítico/metodológico (usuário de referência) em vez de explicitar que o comportamento real desse usuário ainda não foi observado (visto que a seção 1 afirma não ter havido teste, medição ou entrevista).
- Correção: Registrar na coluna de evidência que o papel é uma hipótese de modelagem/persona inicial sem observação empírica direta até a realização de testes ou entrevistas com usuários.

### A4 — Generalização de "consulta processual pelo portal do TRF1" sem distinguir portais/sistemas envolvidos

- Trecho: `O serviço escolhido pelo aluno é a consulta processual pelo portal do TRF1. Para tornar a análise manejável, propõe-se o recorte de consulta pública de processo eletrônico de segundo grau...`
- Justificativa: A redação trata o "portal do TRF1" e a "consulta pública do PJe de segundo grau" como se o recorte estivesse suficientemente definido, mas a própria seção 1 admite que o recorte ainda precisa ser discutido com o aluno e a seção 4 aponta dúvida sobre a unidade efetivamente responsável pelo canal e a fronteira entre consulta pública e acesso a documentos. Sem explicitar o limite entre o portal institucional, o sistema PJe e eventuais outros serviços de consulta do tribunal, o escopo permanece subespecificado.
- Correção: Explicitar na definição de escopo que o recorte provisório cobre apenas a navegação até a consulta pública de 2º grau no PJe por número conhecido, mantendo em aberto a fronteira com outros sistemas/serviços e com o acesso a peças/documentos até validação com o aluno e auditoria.

### A5 — Premissa de "número previamente conhecido" sem tratar o impacto da inconsistência de dígitos no fluxo da consulta

- Trecho: `...com número previamente conhecido.` combinada com `Uma inconsistência documental merece atenção: S2 menciona dezenove dígitos, enquanto o CNJ descreve vinte no padrão de numeração única [S4].`
- Justificativa: Se o recorte pressupõe que a pessoa usuária informa um número previamente conhecido, a divergência entre 19 e 20 dígitos (ou formatação/máscara de numeração única) afeta diretamente a etapa inicial de entrada de dados e a validação da pesquisa. Mencionar a divergência apenas como nota final na seção 4 deixa sem tratamento a implicação prática dessa inconsistência no fluxo descrito na seção 3.
- Correção: Incorporar a verificação da regra de formatação e contagem de dígitos da consulta pública de 2º grau como ponto de checagem direto no fluxo de entrada do usuário e na validação com evidência real.

---

Nota de proveniência adicionada pelo Codex: resposta real do Gemini, obtida em 04/12/2026 no site gemini.google.com/app, modo Auto, sem autenticação. O identificador exato do modelo não foi exposto pela interface. Texto transcrito integralmente com normalização de Markdown; não é auditoria simulada. A pesquisa original foi enviada integralmente, com a tabela convertida em linhas. As sugestões do auditor precisam ser avaliadas criticamente pelo assistente 1.
