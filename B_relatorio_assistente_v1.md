# Pesquisa inicial v1 — atores da consulta pública do PJe/TRF1

**Autor:** Codex, assistente 1. **Estado:** pesquisa inicial; ainda não auditada por outro modelo. **Data:** 31/10/2026.

## 1. Escopo e evidência disponível

O serviço escolhido pelo aluno é a consulta processual pelo portal do TRF1. Para tornar a análise manejável, propõe-se o recorte de consulta pública de processo eletrônico de segundo grau, com número previamente conhecido. A página inicial distingue os links de consulta pública dos links de acesso com certificação digital, e separa primeiro e segundo graus [S1]. Essa distinção orienta a delimitação, mas o recorte ainda precisa ser discutido com o aluno antes do mapa final.

A notícia de orientação do TRF1 descreve a navegação pelo portal e a seleção do grau do processo [S2]. Ela não constitui prova de todos os comportamentos atuais da interface. A FAQ apresenta instruções compatíveis com a seleção da instância [S3]. Não houve teste com um processo real, medição de tempo, entrevista ou observação da operação interna.

## 2. Inventário preliminar de atores

Os nove candidatos abaixo são uma proposta de modelagem a validar, não uma estrutura administrativa oficialmente certificada:

| Ator | Categoria e papel proposto | Situação da evidência |
|---|---|---|
| Pessoa usuária | Demandante que informa o número, pesquisa e interpreta o resultado | Usuário de referência do estudo |
| Advogado ou representante | Apoio eventual para identificar a instância ou interpretar informação | Participação opcional; não presumida em toda consulta |
| Portal institucional do TRF1 | Sistema de orientação e encaminhamento ao canal correto | Links observados documentalmente em S1 |
| Consulta pública do PJe de segundo grau | Sistema que recebe a pesquisa e apresenta a resposta pública | Canal identificado em S1; implementação interna não observada |
| Unidade judiciária responsável pelo processo | Papel funcional ligado à produção e atualização das informações processuais | Hipótese operacional; atribuições específicas pendentes |
| Autoridade judicial competente | Papel funcional nas decisões que originam informações e restrições | Não deve ser tratada como atendente de cada consulta; detalhes pendentes |
| Gestão e operação de TI do TRF1 | Papel de manutenção e sustentação técnica | Participação estrutural proposta; divisão interna não verificada |
| Atendimento de suporte ao PJe | Orientação diante de dificuldade de uso ou falha técnica | Canal de atendimento indicado em S6 |
| CNJ | Ator normativo da padronização; não executor rotineiro da consulta | Padrão de numeração documentado em S4; demais normas a conferir |

## 3. Relações a investigar

A pessoa usuária acessa o portal, escolhe a consulta do segundo grau e envia o critério de pesquisa ao PJe. O sistema responde com informação pública ou com uma mensagem que precisa ser interpretada. O apoio de representante é opcional. Dificuldades técnicas podem levar ao atendimento, mas não se deve desenhar transferência automática entre portal e equipe humana sem evidência. Tampouco há fundamento para afirmar que cada busca dispara uma solicitação à secretaria ou ao CNJ. Esses atores podem manter as condições de funcionamento sem executar uma ação nova a cada requisição.

A relação entre unidade judiciária e informação exibida exige investigação: registrar um ato processual e disponibilizá-lo na consulta não são necessariamente operações simultâneas. Atribuir a um setor específico a aprovação de cada dado seria prematuro. Na futura matriz RACI, o aprovador precisa ser associado a uma atividade e sustentado por evidência; não basta preencher uma coluna para atingir um formato.

## 4. Questões abertas para auditoria e entrevista

É necessário confirmar a fronteira entre consulta pública e acesso a documentos, o papel do atendimento em casos de ausência de resultado, a unidade efetivamente responsável pelo canal e o tratamento de restrições. Uma inconsistência documental merece atenção: S2 menciona dezenove dígitos, enquanto o CNJ descreve vinte no padrão de numeração única [S4]. A orientação não deve ser copiada sem essa ressalva. O recorte, os atores finais e suas relações serão decididos após auditoria e entrevista reais; ainda não existe mapa final validado.

## Fontes oficiais consultadas em 31/10/2026

- [S1 — Portal TRF1: opções de consulta e acesso PJe](https://www.trf1.jus.br/trf1/home/).
- [S2 — TRF1: orientação sobre consulta de processos](https://www.trf1.jus.br/trf1/noticias/justica-a-um-clique-saiba-como-consultar-seus-processos-no-trf1-de-forma-on-line-).
- [S3 — TRF1: perguntas frequentes da Ouvidoria](https://www.trf1.jus.br/trf1/perguntas-para-a-ouvidoria/perguntas-frequentes).
- [S4 — CNJ: numeração única de processos](https://www.cnj.jus.br/numeracao-unica/).
- [S5 — CNJ: Resolução 121/2010, documento oficial](https://atos.cnj.jus.br/files/resolucao_121_05102010_01042019173153.pdf). O portal de atos retornou HTTP 403 nesta consulta; a pesquisa textual localizou o documento oficial, mas a vigência consolidada e eventuais alterações exigem conferência na auditoria.
- [S6 — TRF1: orientações de atendimento PJe](https://trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-).
- [S7 — TRF1: serviço de relatório de indisponibilidade](https://www.trf1.jus.br/trf1/carta-servicos/indisponibilidade-de-sistemas-informatizados).

Não houve acesso a autos reais, dados privados ou ambiente autenticado. Os papéis de bastidor abaixo são hipóteses funcionais, salvo indicação explícita de fonte.

