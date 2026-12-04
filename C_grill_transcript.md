# Entrevista decisória — tarefa 2.1

Aluno: Kin Modesto Sugai. Entrevistador: Codex/OpenAI. Início: 04/12/2026. Contexto: `B_relatorio_assistente_v3.md`, produzido após duas auditorias reais do Gemini.

Estado: oito rodadas concluídas em 04/12/2026. Este arquivo registra as perguntas efetivamente apresentadas, as respostas recebidas e a interpretação de cada decisão. Os textos das perguntas estão normalizados a partir das apresentações no chat; as respostas curtas do aluno foram preservadas literalmente. As decisões D1–D8 fundamentam `C_mapa_atores.md`.

Método: adaptação da entrevista adversarial descrita como `/grill-me` no tutorial 2.1, conduzida neste chat, uma pergunta por vez, com decisões do aluno. Não se declara execução de uma skill instalada: não foi localizada instalação de `grill-me` nos diretórios de skills inspecionados. A entrevista serve à decisão do mapa; não é teste empírico do serviço nem entrevista com servidores do TRF1.

## Rodada 1 — recorte do serviço (concluída)

**Codex:** Qual será o recorte do mapa de atores da tarefa 2.1? O enunciado exige que essa decisão seja sua.

Opções apresentadas:

1. Consulta pública do PJe de 2º grau do TRF1, por número conhecido, pelo portal institucional.
2. Consulta pública do PJe de 1º grau do TRF1, por número conhecido.

**Codex — confirmação apresentada no chat:** confirma o recorte “consulta pública do PJe de segundo grau do TRF1, por número conhecido, pelo portal institucional”?

**Aluno:** sim

**Decisão D1:** consulta pública do PJe de segundo grau do TRF1, por número conhecido, a partir do portal institucional. Primeiro grau e acesso profissional autenticado ficam fora do recorte.

## Rodada 2 — usuário principal (concluída)

**Codex:** Quem será o usuário principal do mapa: o cidadão sem conhecimento jurídico que quer entender o andamento do próprio processo, ou o advogado que acompanha processos profissionalmente?

Opções apresentadas:

1. Cidadão sem conhecimento jurídico que quer entender o andamento do próprio processo.
2. Advogado que acompanha processos profissionalmente.

**Aluno:** 2

**Decisão D2:** o usuário principal será o advogado que acompanha processos profissionalmente. O papel de pessoa usuária passa a ser exercido pelo advogado; eles não serão contados como dois atores distintos apenas para ampliar o mapa. Mantém-se o canal de consulta pública definido em D1.

## Rodada 3 — resultado esperado (concluída)

**Codex:** Para esse advogado, quando a consulta deve ser considerada concluída: ao localizar o processo e identificar o último andamento público, ou somente ao acessar também o documento relacionado, quando disponível publicamente?

Opções apresentadas:

1. Localizar o processo e identificar o último andamento público.
2. Acessar também o documento relacionado, quando disponível publicamente.

**Aluno:** 2

**Decisão D3:** o resultado esperado inclui localizar o processo, identificar o andamento público e acessar o documento relacionado, quando disponível publicamente. A escolha não amplia automaticamente o recorte para acesso autenticado nem implica disponibilidade de todos os documentos.

## Rodada 4 — documento não disponível publicamente (concluída)

**Codex:** Se o documento não estiver disponível na consulta pública, como o mapa deve encerrar esse caminho?

Opções apresentadas:

1. Registrar a limitação e indicar o acesso autenticado como próximo passo fora do mapa.
2. Registrar a limitação e incluir a busca de orientação sobre o acesso pelo canal institucional competente, cuja rota ainda precisa ser confirmada.

**Aluno:** 2

**Decisão D4:** diante de documento não disponível publicamente, o mapa inclui a busca de orientação pelo canal institucional competente, cuja rota deve ficar expressamente pendente de confirmação. A restrição não será tratada automaticamente como falha técnica; não se atribui atendimento garantido a secretaria, gabinete ou Ouvidoria sem evidência.

## Rodada 5 — representação do suporte técnico (concluída)

**Codex:** Em caso de falha técnica, como representar o atendimento indicado na pesquisa?

Opções apresentadas:

1. Separar o assistente virtual institucional do TRF1, como componente de encaminhamento, e a equipe de suporte ao PJe, como ator de atendimento, sem presumir transferência automática.
2. Agrupar ambos em um único canal de suporte ao PJe, explicando na tabela que há uma interface e uma equipe de atendimento.

**Aluno:** 2

**Decisão D5:** agrupar o assistente virtual institucional do TRF1 e a equipe de suporte ao PJe em um único canal de suporte ao PJe. A tabela distinguirá a interface de encaminhamento e a equipe de atendimento; o agrupamento é uma decisão de representação e não prova que formem uma única unidade administrativa. Não se presume transferência automática nem cobertura de todo problema da consulta pública.

## Rodada 6 — atores de bastidor (concluída)

**Codex:** Como representar a unidade judiciária responsável pelo processo e a autoridade judicial competente, que participam da produção das informações consultadas?

Opções apresentadas:

1. Separá-las no mapa, com relações de bastidor identificadas como hipóteses funcionais, sem nova atuação a cada consulta.
2. Agrupá-las em um único ator de produção da informação processual, explicando seus papéis distintos na tabela.

**Aluno:** 1

**Decisão D6:** manter separados a unidade judiciária responsável pelo processo e a autoridade judicial competente. Suas relações com a produção e o registro das informações são hipóteses funcionais de bastidor, sem atribuição de nova atuação ou aprovação a cada consulta. A unidade exata e a divisão concreta de competências não foram verificadas.

## Rodada 7 — sustentação técnica e normatização (concluída)

**Codex:** Você quer incluir a gestão e operação de TI do TRF1 e o CNJ no mapa, como atores de contexto, ligados respectivamente à sustentação técnica e à padronização numérica, sem participação direta em cada busca?

Opções apresentadas:

1. Sim, incluir ambos no mapa com relações de contexto identificadas.
2. Mantê-los apenas nas notas explicativas, fora do diagrama principal.

**Aluno:** 1

**Decisão D7:** incluir a gestão e operação de TI do TRF1 e o CNJ no mapa como atores de contexto. TI relaciona-se à sustentação técnica, com divisão de atribuições pendente; o CNJ relaciona-se à padronização numérica. Nenhum deles será representado como destinatário ou executor de cada busca.

## Rodada 8 — formato do artefato final (concluída)

**Codex — contexto para a escolha:** as decisões anteriores permitem representar oito elementos: advogado (pessoa usuária principal); portal institucional do TRF1; consulta pública do PJe de segundo grau; canal de suporte ao PJe (assistente virtual institucional do TRF1 e equipe de suporte agrupados); unidade judiciária responsável pelo processo; autoridade judicial competente; gestão e operação de TI do TRF1; CNJ. A busca de orientação sobre documento indisponível terá rota marcada como pendente, conforme D4. Os componentes técnicos serão distinguidos de pessoas e instituições.

**Codex:** Qual formato você prefere para o mapa final?

Opções apresentadas:

1. Diagrama Mermaid com relações identificadas, acompanhado de tabela com os atores, papéis e limites da evidência.
2. Matriz RACI por atividade, mantendo como pendentes as responsabilidades institucionais que não foram comprovadas.

**Aluno:** 1

**Decisão D8:** produzir diagrama Mermaid acompanhado de tabela de atores, papéis e limites da evidência. As relações terão rótulos; dependências de bastidor e rotas pendentes serão distinguidas das interações de consulta. A tabela preservará entradas, saídas e rastreabilidade às decisões.

## Encerramento e efeitos sobre a pesquisa

As oito respostas foram recebidas individualmente neste chat. O mapa foi produzido depois da resposta da rodada 8. A escolha do advogado em D2 substitui a persona genérica da pesquisa e elimina a duplicação entre usuário e representante. D5 reúne interface e equipe em um único canal, sem negar os componentes distintos descritos na v3. D6 e D7 mantêm explícitos bastidores e normatização. D4 preserva a incerteza sobre a rota de orientação relativa a documentos. O mapa é uma síntese decidida para fins acadêmicos; as escolhas do aluno não são evidência de competências internas do tribunal.
