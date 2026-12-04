# Mapa de atores — consulta pública do PJe de segundo grau do TRF1

Autor: Kin Modesto Sugai. Elaboração com apoio do Codex/OpenAI em 04/12/2026, após pesquisa v3, duas auditorias reais pelo Gemini e oito rodadas de entrevista com o aluno.

## Serviço e objetivo decidido

O serviço é a consulta pública de processo eletrônico no PJe de segundo grau do Tribunal Regional Federal da 1ª Região, a partir do portal institucional, por número conhecido (**D1, rodada 1**). O usuário principal é o **advogado que acompanha processos profissionalmente**, atuando neste canal público (**D2, rodada 2**). Não se cria um segundo ator chamado cidadão ou pessoa usuária para duplicar esse papel.

O resultado desejado é localizar o processo, conhecer o andamento público e acessar o documento relacionado, quando disponível publicamente (**D3, rodada 3**). Acesso profissional autenticado, peticionamento, assinatura, primeiro grau e outros sistemas ficam fora do recorte. Documento não disponível conduz à busca de orientação sobre o acesso, com rota institucional explicitamente pendente de confirmação (**D4, rodada 4**).

## Diagrama sociotécnico

```mermaid
flowchart LR
    subgraph Consulta["Interações da consulta pública"]
        ADV["Advogado — pessoa usuária principal"]
        PORTAL["Portal institucional do TRF1"]
        PJE["Consulta pública do PJe de segundo grau"]
        SUP["Canal de suporte ao PJe — interface e equipe agrupadas"]
    end
    subgraph Bastidores["Contexto e bastidores — sem nova ação por busca"]
        JUD["Autoridade judicial competente"]
        UNI["Unidade judiciária responsável pelo processo"]
        TI["Gestão e operação de TI do TRF1"]
        CNJ["CNJ"]
    end
    ADV -->|"acessa o portal para localizar o canal"| PORTAL
    PORTAL -->|"oferece link da consulta de segundo grau"| PJE
    ADV -->|"confere e informa o número conhecido"| PJE
    PJE -->|"retorna a informação pública disponível"| ADV
    ADV -->|"se houver falha técnica, pode iniciar contato"| SUP
    SUP -->|"orientação técnica: cobertura específica a confirmar"| ADV
    JUD -.->|"hipótese funcional: origina decisões a registrar"| UNI
    UNI -.->|"hipótese funcional: produz e registra informação processual"| PJE
    TI -.->|"hipótese de sustentação: atribuições detalhadas pendentes"| PJE
    CNJ -.->|"contexto normativo: padronização do número processual"| PJE
```

**Legenda:** linhas contínuas representam a interação pública documentada ou o caminho analítico de contato eventual indicado no rótulo; não significam transferência automática ou atendimento garantido. Linhas pontilhadas representam dependências de contexto e hipóteses de bastidor, sem sincronismo nem atuação nova a cada busca. Cada caixa representa um dos oito elementos da tabela; os dois agrupamentos visuais não são atores adicionais. Não há indicação de duração ou prazo de resolução.

A busca de orientação sobre documento indisponível integra a jornada, mas **não recebe uma seta para um ator específico**: esse destinatário ainda não foi comprovado. D4 autoriza representar a necessidade de orientação, sem transformar suporte técnico, secretaria ou Ouvidoria em destinatário presumido. Essa exceção está detalhada abaixo e faz parte do mapa.

## Tabela de atores, componentes e papéis

| # | Ator ou componente | Categoria | Papel e relações | Entrada na jornada | Saída ou limite | Evidência e decisão |
|---|---|---|---|---|---|---|
| 1 | Advogado | Pessoa, demandante principal | Acessa o portal; confere o número; consulta o PJe; interpreta andamento; procura documento e eventual orientação | Necessidade de acompanhar processo com número conhecido | Documento público acessado, informação obtida, ou necessidade de orientação registrada | Persona escolhida pelo aluno, não comportamento observado; D1–D4 |
| 2 | Portal institucional do TRF1 | Componente técnico, orientação | Oferece encaminhamento ao canal e grau adequados; não executa a consulta no lugar do PJe | Advogado procura acesso ao serviço | Encaminhamento à consulta pública de segundo grau | Página oficial de consulta [F1]; D1 e D8 |
| 3 | Consulta pública do PJe de segundo grau | Componente técnico, consulta | Recebe critério e apresenta informação pública; limitações de documentos não são prova de erro | Advogado inicia a consulta pelo número | Resposta pública ou dificuldade/limitação a interpretar | Canal documentado em F1 e orientação F6; interface atual não testada; D1 e D3 |
| 4 | Canal de suporte ao PJe | Canal sociotécnico, atendimento eventual | Agrupa assistente virtual institucional do TRF1, como interface de encaminhamento, e equipe de suporte, como atendimento; contato iniciado pelo advogado | Dificuldade técnica motiva busca de atendimento | Orientação, encaminhamento ou necessidade de retorno; sem garantia de resolução | F2 e F7 comprovam existência/caminho; cobertura específica da consulta pública aberta; D5 |
| 5 | Unidade judiciária responsável pelo processo | Organização, bastidor | Hipótese funcional de produção/registro das informações, relacionada à autoridade judicial e aos dados consultáveis | Contexto anterior à busca, quando o processo recebe registros | Permanece no ciclo processual; não há atendimento ou ação nova presumida por consulta | Unidade concreta e atribuições não verificadas; não recebe automaticamente a demanda D4; D6 |
| 6 | Autoridade judicial competente | Pessoa/função, bastidor | Hipótese funcional de origem das decisões relacionadas ao registro processual; distinta da unidade judiciária | Produção de decisão no ciclo do processo | Não aprova cada consulta nem atende necessariamente o advogado | Relação funcional proposta, sem observação interna; D6 |
| 7 | Gestão e operação de TI do TRF1 | Organização, sustentação | Contexto de sustentação do PJe; não se confunde com atendimento ao advogado | Condições técnicas que antecedem e sustentam a consulta | Atuação continuada; divisão administrativa e operacional pendente | F2 identifica a Secin em orientação técnica; detalhes são hipóteses; D7 |
| 8 | CNJ | Instituição, normatização | Contexto de padronização da numeração processual; não recebe nem responde à busca individual | Definição prévia do padrão de identificação | Fora da execução da consulta individual | F3/F4 com evidência indireta nesta pesquisa; D7 |

Há oito elementos distintos, incluindo componentes técnicos explicitamente tipados. Não se atribui responsabilidade administrativa ao software. O agrupamento do canal de suporte é uma escolha de representação, **não a afirmação de uma única unidade administrativa**. A tecnologia do assistente virtual não foi verificada: o mapa não o rotula como inteligência artificial.

## Resultados e exceções decididos

1. **Resultado esperado:** o advogado identifica andamento e acessa o documento relacionado disponível publicamente. O acesso autenticado continua fora do mapa (D1–D3).
2. **Documento não disponível:** registra-se a limitação e a busca de orientação sobre acesso. O canal institucional competente e o destinatário são pendências, sem seta que os invente. Restrição documental não é automaticamente defeito técnico (D4).
3. **Falha técnica:** o advogado pode procurar o canal de suporte agrupado. A tabela diferencia interface e equipe; não se presume transbordo automático, atendimento integral do canal público ou prazo garantido (D5).
4. **Busca sem resultado:** conferir número, grau e sistema antes de interpretar. Não inferir inexistência, sigilo ou indisponibilidade apenas desse resultado. Trata-se de cautela da pesquisa v3, não de uma resposta observada na interface.

A notícia do TRF1 menciona dezenove dígitos [F6], em divergência com o padrão de vinte descrito pelo CNJ [F3/F4]. Essa divergência permanece documentada: não se corta um dígito do número nem se declara que zeros iniciais explicam o caso. A máscara e o comportamento de validação locais não foram observados.

## Rastreabilidade das escolhas

| Rodada | Decisão efetiva do aluno | Efeito no mapa |
|---|---|---|
| 1 | Confirmou segundo grau, número conhecido e portal | Delimitação de serviço, canal e órgão |
| 2 | Escolheu advogado | Um único demandante principal, sem duplicação com cidadão |
| 3 | Escolheu incluir documento público relacionado | Critério de resultado inclui documento quando disponível |
| 4 | Escolheu buscar orientação sobre acesso | Exceção descrita com rota pendente, sem destinatário inventado |
| 5 | Escolheu agrupar interface e equipe | Um canal de suporte, com papéis internos explicados |
| 6 | Escolheu separar unidade e autoridade judicial | Duas caixas de bastidor e hipóteses funcionais identificadas |
| 7 | Escolheu incluir TI e CNJ | Contexto técnico e normativo distinto da consulta individual |
| 8 | Escolheu Mermaid e tabela | Este diagrama acompanhado de inventário e limites da evidência |

As respostas e perguntas estão em [C_grill_transcript.md](C_grill_transcript.md). Os ajustes de persona e agrupamento decorrem da entrevista posterior à [pesquisa v3](B_relatorio_assistente_v3.md), sem alterar retroativamente as pesquisas e auditorias.

## Fontes e limites

Fontes e tentativas documentadas em 04/12/2026; ver o detalhamento de evidência e os gatilhos das auditorias na pesquisa v3.

- [F1 — TRF1, Consulta Processual](https://www.trf1.jus.br/trf1/processual/consulta-processual): separação de canais e graus.
- [F2 — TRF1, orientação PJe de 15/01/2026](https://www.trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-): orientação técnica e caminho de atendimento, em contexto também autenticado.
- [F3 — CNJ, Numeração Única](https://www.cnj.jus.br/numeracao-unica/) e [F4 — Resolução 65/2008](https://atos.cnj.jus.br/atos/detalhar/119): conteúdo indexado de domínio oficial retornado por mecanismo de busca; sem conferência direta integral da norma.
- [F6 — TRF1, orientação de consulta de 02/12/2024](https://www.trf1.jus.br/trf1/noticias/justica-a-um-clique-saiba-como-consultar-seus-processos-no-trf1-de-forma-on-line-): limitações documentais e divergência numérica; não prova do funcionamento atual.
- [F7 — TRF1, Assistente Virtual](https://www.trf1.jus.br/trf1/servicos/assistente-virtual): existência de tópicos de atendimento PJe e unidades processantes, sem teste de encaminhamento.

O mapa é uma modelagem acadêmica decidida pelo aluno. Não houve consulta a autos reais, identificação de servidores, medição de serviço ou confirmação de competências administrativas. A entrevista decide a representação; não elimina lacunas de evidência sobre o tribunal.
