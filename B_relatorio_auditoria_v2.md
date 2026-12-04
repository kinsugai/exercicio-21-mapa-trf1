# Segunda Auditoria — Revisão v2 (Codex, assistente 1)

Auditor: Gemini (assistente 2)

Objeto auditado: Pesquisa v2 — consulta pública do PJe de segundo grau do TRF1 (04/12/2026)

Escopo desta verificação: Verificação de status dos achados A1–A5 da auditoria anterior, identificação de novas falhas substantivas (V2-1 em diante) e consolidação de pontos em aberto, sem inventar acesso a fontes externas.

## 1. Verificação dos achados da Auditoria v1 (A1–A5)

- A1 (Rastreabilidade do atendimento de suporte ao PJe e tratamento de S7) — Parcialmente resolvido.

O assistente 1 esclareceu que o caminho de atendimento consta no parágrafo final de `F2` (antiga `S6`), explicitou as opções do assistente virtual e retirou `S7` da cadeia probatória de suporte. Contudo, o escopo efetivo desse atendimento para usuários externos da consulta pública (em oposição a usuários autenticados com certificado/assinatura, contexto também presente em `F2`) permanece em aberto e ainda não foi validado.

- A2 (Mistura de sistemas e atores organizacionais sem critério explícito) — Resolvido.

A v2 adotou explicitamente uma abordagem de mapa sociotécnico, tipou a tabela em atores organizacionais/pessoas (sete papéis) e componentes técnicos (dois componentes) e condicionou o uso futuro de matriz RACI à comprovação empírica de atividades e responsáveis institucionais. O critério de modelagem ficou claro e coerente.

- A3 (Rótulo "Usuário de referência" usado como evidência empírica) — Resolvido.

A v2 reclassificou a Pessoa usuária como persona de modelagem, sem comportamento observado, eliminando a ambiguidade metodológica entre papel analítico e evidência empírica.

- A4 (Generalização do escopo entre portal institucional e sistema de consulta) — Parcialmente resolvido.

A v2 delimitou melhor o recorte (início na necessidade de consulta, exclusão explícita de 1º grau, jurisprudência, peticionamento e acesso autenticado) e substituiu a referência genérica à página inicial pela página específica de consulta processual (`F1`). Permanece parcialmente aberto porque a confirmação definitiva do recorte depende da entrevista com o aluno e da verificação empírica da fronteira entre consulta pública e acesso a peças processuais.

- A5 (Impacto da inconsistência de dígitos no fluxo inicial de consulta) — Parcialmente resolvido.

A conferência do número foi incorporada ao início do fluxo analítico com base no padrão nacional de 20 dígitos (`F3`/`F4`) e na ressalva sobre zeros iniciais (`F4`), mantendo explícito que a máscara local do PJe não foi observada. Resta aberto o comportamento real da interface local e a explicação para a menção anterior a 19 dígitos (antiga `S2`, omitida na v2).

## 2. Novos problemas substantivos identificados na v2

### V2-1 — Contradição interna no inventario sobre o assistente virtual / chatbot de triagem

- Trecho: Seção 2: `Fornecedor privado, chatbot de triagem, gestor de contrato e auditor operacional não são acrescentados sem evidência.` em confronto com Seção 3: `F2 orienta o caminho pelo assistente virtual, nas opções “Acesso aos Sistemas do TRF1” e “Atendimento Usuário PJe”.`
- Justificativa: A Seção 2 exclui expressamente o "chatbot de triagem" da listagem de componentes/atores sob o argumento de ausência de evidência, enquanto a Seção 3 afirma, com base em `F2`, que o atendimento passa exatamente por um assistente virtual com opções de triagem (Acesso aos Sistemas do TRF1 e Atendimento Usuário PJe). Se o assistente virtual é o canal intermediário documentado em `F2` para acionar o suporte, excluí-lo sem justificar por que ele difere de um "chatbot de triagem" cria uma incoerência interna entre o inventário e o fluxo.
- Correção: Alinhar as Seções 2 e 3: ou incluir o assistente virtual institucional do TRF1 como componente técnico de triagem documentado em `F2` (delimitando que seu funcionamento para consulta pública ainda requer verificação), ou explicar explicitamente na Seção 2 por que o assistente virtual mencionado em `F2` não foi modelado como componente separado.

### V2-2 — Omissão da fonte S2 (19 dígitos) sem fechar a rastreabilidade da divergência documental

- Trecho: Seção 3: `O padrão nacional completo é NNNNNNN-DD.AAAA.J.TR.OOOO, com vinte dígitos [F3/F4]. Isso não prova que a interface local exija todos eles nem como mascara campos: F4 admite funcionalidades relativas a zeros iniciais.` (e ausência da antiga `S2` na Seção 5).
- Justificativa: Na v1, a divergência documental (19 dígitos em `S2` vs. 20 dígitos no padrão CNJ) foi apontada como achado relevante. Na v2, o assistente 1 substituiu a explicação pela ressalva geral de "zeros iniciais" da Resolução 65/2008 (`F4`) e suprimiu `S2` da lista de fontes sem esclarecer se a menção a 19 dígitos na notícia do próprio TRF1 era erro editorial, omissão de dígito verificador/zero à esquerda ou referência a formato legado. Apagar a fonte divergente em vez de registrar o vínculo enfraquece a memória auditável entre v1 e v2.
- Correção: Manter o registro documental da divergência entre a orientação institucional anterior (`S2`) e o padrão CNJ (`F3`/`F4`) como hipótese explícita a verificar na interface real do PJe, em vez de apenas removê-la silenciosamente.

### V2-3 — Qualificação imprecisa de F3, F4 e F5 quanto ao modo de obtenção da evidência

- Trecho: `F3 — CNJ, Numeração Única ... texto recuperado por busca oficial; abertura direta falhou.` / `F4 — CNJ, Resolução 65/2008 ... recuperados em busca oficial.` / `F5 — CNJ, Resolução 121/2010 ... busca localizou cadastro com alterações; abertura da íntegra falhou.`
- Justificativa: Dizer que o texto foi "recuperado por busca oficial" quando a abertura direta da URL falhou mistura o mecanismo de descoberta (indexação/trecho retornado por mecanismo de busca) com o acesso direto à fonte primária oficial. Embora o assistente 1 seja transparente ao admitir que a abertura direta falhou, chamar um snippet de motor de busca de "busca oficial" superestima o grau de verificação direta do texto normativo.
- Correção: Registrar com precisão metodológica que `F3`, `F4` e `F5` foram verificadas via indexação/resumo de mecanismo de busca (evidência indireta), mantendo a pendência de conferência direta na íntegra das páginas/atos oficiais quando acessíveis.

### V2-4 — Ausência de critério de fronteira para a "unidade competente" em dúvida processual

- Trecho: Seção 3: `dúvida processual pode motivar orientação pela unidade competente, cuja rota exata permanece aberta.` e Seção 2: `Unidade judiciária responsável pelo processo | Organização, bastidor | Papel funcional de registro processual proposto; unidade e atribuições concretas pendentes de validação`
- Justificativa: A Seção 3 introduz uma interação direta de atendimento/orientação entre a pessoa usuária e a "unidade competente" para dúvidas processuais, enquanto a Seção 2 caracteriza a Unidade judiciária responsável pelo processo exclusivamente como papel de bastidor de registro processual. Falta delimitar se o atendimento ao público externo por dúvida processual ocorre via unidade judiciária (secretaria/gabinete), balcão virtual ou ouvidoria (`S3` da v1, também abandonada na v2 sem justificativa).
- Correção: Explicitar que o canal de atendimento para dúvidas processuais (secretaria da unidade, balcão virtual ou Ouvidoria) é um ponto em aberto distinto do suporte técnico de TI, evitando atribuir atendimento externo direto à unidade de bastidor sem evidência.

## 3. Síntese dos pontos abertos para a próxima etapa (entrevista e verificação empírica)

- Validação de escopo com o aluno: confirmar se o recorte se limita à consulta pública de 2º grau no PJe por número conhecido e se o artefato final será diagrama sociotécnico + tabela (sem RACI prematura).
- Teste empírico controlado (sem dados privados): observar o comportamento real da interface pública do PJe/TRF1 quanto à máscara de entrada (tratamento de 19 vs. 20 dígitos e zeros à esquerda) e às mensagens exibidas em caso de busca sem resultado.
- Delimitação dos canais de atendimento: verificar se as opções do assistente virtual em `F2` atendem usuários externos da consulta pública ou apenas usuários autenticados, e qual canal (suporte TI, Ouvidoria ou unidade judiciária) responde a falhas técnicas vs. dúvidas processuais.
- Conferência normativa direta: obter acesso direto à íntegra consolidada da Resolução CNJ 121/2010 (`F5`) e da Resolução CNJ 65/2008 (`F4`) para fechar a fronteira jurídica entre divulgação básica e restrição de acesso a documentos.

---

Nota de proveniência adicionada pelo Codex: segunda resposta real do Gemini obtida em 04/12/2026, na mesma conversa da primeira auditoria, https://gemini.google.com/app/759e75fcfc32d97d . Modo Auto; versão exata não exposta. A v2 foi enviada integralmente, com tabela convertida em linhas. Texto transcrito integralmente com normalização de Markdown. Não houve declaração do auditor de acesso direto às fontes. As recomendações são objeto de análise crítica na v3.
