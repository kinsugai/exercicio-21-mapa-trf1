# Exercício 2.1 — consulta processual do TRF1

Autor: Kin Modesto Sugai. Pesquisa com apoio do Codex/OpenAI; auditorias externas pelo Gemini. Atualizado em 04/12/2026.

**Estado: concluído, publicado e submetido. Nota oficial: 96/100, confirmada em `autograde notas`, uma tentativa.**

O aluno confirmou a consulta pública do PJe de segundo grau do TRF1, por número conhecido, a partir do portal institucional. O usuário principal é o advogado que acompanha processos profissionalmente. O objetivo inclui andamento e documento relacionado disponível publicamente; quando necessário, registra-se a busca de orientação, com rota de acesso documental ainda pendente de confirmação.

## Índice dos oito entregáveis

- [Meta-prompt](A_meta_prompt.md).
- [Pesquisa inicial do assistente 1 — Codex](B_relatorio_assistente_v1.md).
- [Primeira auditoria real — Gemini](B_relatorio_auditoria_v1.md).
- [Pesquisa revisada v2 — Codex](B_relatorio_assistente_v2.md).
- [Segunda auditoria real — Gemini](B_relatorio_auditoria_v2.md).
- [Pesquisa final v3 — Codex](B_relatorio_assistente_v3.md).
- [Entrevista decisória — oito rodadas concluídas](C_grill_transcript.md).
- [Mapa final em Mermaid e tabela](C_mapa_atores.md).

## Método e limites

As duas auditorias são respostas reais do Gemini no modo Auto, obtidas sem autenticação em 04/12/2026; a versão exata do modelo não foi exposta pela interface. Codex revisou cada apontamento e preservou as limitações das fontes. Os cinco relatórios têm mais de 300 palavras; o meta-prompt tem mais de 200.

A entrevista foi conduzida neste chat, uma pergunta por vez, como adaptação do método `/grill-me`; não se declara execução de uma skill instalada. As respostas do aluno foram preservadas e as decisões D1–D8 fundamentam o mapa com oito elementos, relações, entradas, saídas e limites da evidência. A consulta pública não foi testada com autos reais nem houve verificação interna de competências administrativas.

## Avaliação

Submissão realizada pelo CLI oficial `autograde validar 2.1`, conforme autorização do aluno, em **04/12/2026, às 20h33, horário de Brasília**. O serviço retornou `written=True`; o histórico oficial de `autograde notas` confirmou **96/100**, em uma tentativa.

- Identificador: `2b0c8a47742843789417d58da4c616ce`.
- Commit dos artefatos avaliados: `8fa48f9270e500ce9d5ef2be1f199dc090e680d9`.
- Todos os critérios receberam pontuação integral, exceto relações explícitas: **4/8**. O avaliador descontou quatro pontos pela ausência de destinatário confirmado na rota de orientação sobre documento indisponível. Essa limitação de evidência foi mantida expressamente, em vez de atribuir atendimento sem comprovação.
- Repositório público: https://github.com/kinsugai/exercicio-21-mapa-trf1 .

O marcador `.autograde-exercise` contém `2.1`. Os oito artefatos avaliados foram preservados; esta atualização do README apenas registra o resultado.

