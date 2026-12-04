# Pesquisa v2 — consulta pública do PJe de segundo grau do TRF1

Assistente 1: Codex/OpenAI. Data: 04/12/2026. Revisão motivada pelos cinco achados da auditoria real do Gemini, conservada em B_relatorio_auditoria_v1.md. A pesquisa é documental e exploratória; não houve entrevista, teste com processo real ou inspeção de bastidores.

## 1. Escopo e critérios de modelagem

O recorte provisório é a consulta pública de processo no PJe de segundo grau do TRF1 por pessoa que já dispõe do número, iniciando no portal institucional. O começo é a necessidade de conhecer o andamento público; o término é obter informação pública compreensível, registrar a impossibilidade de consulta ou buscar orientação. A confirmação do aluno ocorrerá na entrevista, depois das auditorias. Excluem-se primeiro grau, outros sistemas, jurisprudência, peticionamento, assinatura e acesso profissional autenticado. O portal é a porta de orientação; a consulta é executada em sistema distinto. A página específica de consulta distingue os graus, o acesso com certificação e outros sistemas [F1].

Adota-se mapa sociotécnico: pessoas e instituições são atores organizacionais; portal e consulta PJe são componentes técnicos representados separadamente. Isso permite visualizar dependências sem atribuir a software a responsabilidade de um gestor. Usaremos diagrama acompanhado de tabela, caso essa escolha seja confirmada pelo aluno; uma RACI exigiria atividades e responsáveis institucionais comprovados.

## 2. Inventário revisado e evidências

| Ator ou componente | Categoria | Papel e limite da evidência |
|---|---|---|
| Pessoa usuária | Pessoa, demandante | Informa número e interpreta resposta; persona de modelagem, sem comportamento observado |
| Advogado ou representante | Pessoa, apoio eventual | Ajuda a conferir número/interpretar informação; hipótese de participação opcional |
| Unidade judiciária responsável pelo processo | Organização, bastidor | Papel funcional de registro processual proposto; unidade e atribuições concretas pendentes de validação |
| Autoridade judicial competente | Pessoa/função, bastidor | Origina decisões processuais; relação com o dado exibido é hipótese funcional, sem ação nova por busca |
| Gestão e operação de TI do TRF1 | Organização, sustentação | A notícia identifica a Secin como autora de orientação técnica [F2]; divisão de operação/manutenção não comprovada |
| Atendimento de suporte ao PJe | Organização, suporte | F2 documenta caminho para atendimento, sem provar escopo de todos os problemas de consulta pública |
| CNJ | Instituição, normatização | Referência de padronização numérica [F3/F4]; não operador nem destinatário de cada busca |
| Portal institucional do TRF1 | Componente técnico | Orienta a escolha de canal e grau [F1] |
| Consulta pública do PJe de segundo grau | Componente técnico | Canal de consulta para usuários em geral [F1]; comportamento detalhado da interface não testado |

São sete papéis humanos/institucionais e dois componentes. Fornecedor privado, chatbot de triagem, gestor de contrato e auditor operacional não são acrescentados sem evidência.

## 3. Fluxo analítico e falhas de consulta

A pessoa usuária localiza o canal, confirma o segundo grau e confere o número antes de pesquisar. O padrão nacional completo é NNNNNNN-DD.AAAA.J.TR.OOOO, com vinte dígitos [F3/F4]. Isso não prova que a interface local exija todos eles nem como mascara campos: F4 admite funcionalidades relativas a zeros iniciais. Essa checagem entra no fluxo como orientação analítica, não como descrição de uma validação já observada no PJe.

Uma busca sem resultado não prova inexistência do processo: deve motivar conferência de número, grau e sistema, sem concluir por sigilo ou indisponibilidade. Esses são possíveis caminhos a investigar, não diagnósticos. Problema técnico pode motivar contato iniciado pela pessoa com suporte; dúvida processual pode motivar orientação pela unidade competente, cuja rota exata permanece aberta. Não há evidência de transferência automática, prazo garantido, sincronismo de atualização ou atendimento humano a cada pesquisa.

F2 orienta o caminho pelo assistente virtual, nas opções “Acesso aos Sistemas do TRF1” e “Atendimento Usuário PJe”. Como a notícia também trata de certificado e assinatura, não se extrapolam essas instruções ao uso público. S7 da v1 fica como referência de investigação de indisponibilidade, não prova do papel de suporte. A existência de divulgação pública não equivale a acesso irrestrito a todos os documentos. A página do CNJ da Resolução 121/2010 é localizada com indicação de alterações, mas sua íntegra atual não foi recuperada nesta sessão [F5]; fronteiras documentais ficam explicitamente pendentes.

## 4. Resposta individual à auditoria v1

- **A1 — corrigida e parcialmente defendida:** a fonte S6 efetivamente contém orientação de atendimento (parágrafo final de F2). A v1 não apresentou essa sustentação com precisão. A v2 expõe o caminho, limita sua aplicação e deixa S7 fora da cadeia probatória de suporte. Escopo do atendimento para consulta pública continua aberto.
- **A2 — corrigida quanto ao critério, defendida quanto à presença de sistemas:** um mapa sociotécnico pode representar componentes; eles ficam tipados e separados de responsáveis organizacionais, sem RACI artificial.
- **A3 — corrigida:** a pessoa usuária é persona analítica e sua atividade não constitui evidência empírica. A entrevista futura decidirá recorte e mapa, sem se apresentar como teste do serviço.
- **A4 — corrigida com ressalva:** a v1 já excluía canais, mas a v2 explicita fronteira portal/PJe e começa a substituir a referência genérica à home pela página específica F1. O recorte continua provisório até decisão do aluno.
- **A5 — corrigida e aberta na implementação:** a checagem do número passa à entrada do fluxo. F3/F4 confirmam o padrão nacional; não se afirma regra de máscara/validação local sem observação.

## 5. Fontes e pendências verificáveis

Fontes consultadas em 04/12/2026 pelo assistente 1:

- [F1 — TRF1, Consulta Processual](https://www.trf1.jus.br/trf1/processual/consulta-processual): separação explícita de canais.
- [F2 — TRF1, orientação PJe, 15/01/2026](https://www.trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-): Secin e caminho de atendimento, em contexto também autenticado.
- [F3 — CNJ, Numeração Única](https://www.cnj.jus.br/numeracao-unica/): texto recuperado por busca oficial; abertura direta falhou.
- [F4 — CNJ, Resolução 65/2008](https://atos.cnj.jus.br/atos/detalhar/119): padrão e ressalva de zeros iniciais recuperados em busca oficial.
- [F5 — CNJ, Resolução 121/2010](https://atos.cnj.jus.br/atos/detalhar/92): busca localizou cadastro com alterações; abertura da íntegra falhou. Não se declara conferência integral do texto vigente.

Pendências: confirmar escopo com aluno; distinguir busca sem resultado de falha técnica; verificar suporte específico e unidades responsáveis; conferir a interface e a norma consolidada antes de qualquer orientação operacional ou jurídica. A versão não é certificação do funcionamento interno do tribunal.
