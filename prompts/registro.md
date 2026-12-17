# Prompts de IA

Ferramenta: Claude Code (extensão do VS Code), com agentes especialistas.

Este registro é uma **seleção** dos prompts que definiram a solução e dos que corrigiram erros, na ordem em que devem
ser executados para refazer o caminho passo a passo. Ficaram fora os operacionais (abrir pasta, onde clicar, como rodar
um comando). Os prompts entre aspas estão com a gramática revisada e, onde faltava, com o contexto que estava na
conversa. Os pedidos da sessão principal aos agentes estão resumidos.

## Como montei o time de agentes

Em vez de pedir tudo a uma conversa só, montei um time: uma sessão principal orquestra quatro agentes, cada um com uma
atividade, uma pasta e um limite.

![Samuel decide, a sessão principal orquestra e quatro agentes especialistas executam](time-de-agentes.png)

| Agente | Atividade | Limite | O que entregou |
|---|---|---|---|
| Fluxogramas | Desenhar o problema e a solução | Só altera a própria pasta | Fluxos AS-IS e TO-BE em Graphviz e BPMN |
| Automação | Construir | Só altera a própria pasta | Expressões e passo a passo do fluxo e desenho da versão final |
| Testes | Tentar quebrar a solução | Não corrige, reporta | Resultado esperado do kit, calculado à parte |
| Segurança | Procurar vulnerabilidades | Só lê: não tem ferramenta para alterar arquivos | Achados em duas rodadas, com cenário, severidade e correção |

A sessão principal cuidou da análise, da página técnica e do pacote do fluxo. Eu importei o fluxo e rodei os testes no tenant.
O repositório tem só a solução final: o material de trabalho dos agentes ficou fora.

Três decisões minhas definiram esse desenho:

1. **Entender o problema antes de construir.** Pedi primeiro o fluxo do trabalho como ele é hoje. Os pontos de dor, em
   vermelho, e as pegadinhas do item 3 viraram requisitos e, depois, testes.

   ![Fluxo AS-IS: o trabalho manual de hoje, com os pontos de dor em vermelho](../analise/fluxo-do-problema.png)

2. **Quem constrói não aprova o próprio trabalho.** O agente de testes calcula o resultado por conta própria, e o de segurança
   não corrige o que encontra. Foi assim que apareceu a divergência do item 8.
3. **Validar a segurança por uma referência conhecida.** Escolhi o OWASP Top 10:2025, para a revisão seguir uma lista
   pública de riscos, e não só a opinião da IA. Foram 17 achados no desenho da versão final e 12 no protótipo. Os
   principais, e o que fiz com cada um:

| Achado | Categoria OWASP | O que fiz |
|---|---|---|
| No fluxo, um anexo com o link em outro formato sumia do resumo, sem aviso | A10 Mishandling of Exceptional Conditions | **Corrigido** e testado no tenant: sai como suspeito, para conferência |
| No fluxo, duas mensagens de erro prometiam o que ele não faz | A10 | **Corrigido:** os textos dizem o que acontece de fato |
| Qualquer tipo de arquivo é extraído, até executável | A06 Insecure Design | Requisito da versão final: lista de extensões permitidas; o resto vai para a quarentena |
| Uma extração interrompida no meio pode virar "já baixado" no reenvio | A10 | Limitação declarada; na versão final, extrair em pasta temporária e mover no fim |
| O histórico guarda o link completo, que abre os dados sem login | A09 Security Logging and Alerting Failures | Limitação declarada; na versão final, logs sem o id completo |
| O dígito verificador do processo não é conferido | A06 | Requisito da versão final: avisar o advogado, sem rejeitar o e-mail |
| A extração de ZIP do SharePoint não documenta como trata um ZIP malicioso | A01 Broken Access Control e A06 | **Em aberto:** bloqueio antes da versão final e maior risco na página técnica |

A revisão foi por leitura e não achou como burlar a validação do link. O que o fluxo ainda não cobre está em [`power-automate/README.md`](../power-automate/README.md#o-que-muda-na-versão-final).

## 1. Entender antes de construir

Prompts meus para a sessão principal.

| # | Prompt | O que saiu |
|---|---|---|
| 1 | "Abra os arquivos desta pasta (o enunciado e o kit) e entenda o case: o problema, o que precisa ser entregue e as regras de entrega." | Leitura do enunciado, dos e-mails, dos anexos e do servidor simulado |
| 2 | "Este case não avalia só a parte técnica, mas também a minha linha de raciocínio. Quero começar por um fluxograma do processo de hoje (AS-IS), para entender o problema, e depois gerar o fluxo proposto (TO-BE). Use o Graphviz ou outra biblioteca que achar melhor." | O trabalho manual de hoje, etapa por etapa, e onde a automação entra ou para e devolve para uma pessoa |
| 3 | "Antes de começarmos o fluxo, liste as pegadinhas que o case pode ter, para eliminarmos cada uma no TO-BE." | Domínio falso, link expirado, anexo com dois links, `contrato.pdf` repetido, subpasta no ZIP e assunto sem processo. Viraram requisitos e, depois, testes |
| 4 | "Quero montar um time de agentes especialistas, orquestrados por uma sessão principal: um agente para os fluxogramas (Graphviz), outro para a automação (vou usar o Power Automate), outro para os testes da automação e outro para verificar vulnerabilidades de acordo com o OWASP Top 10." | Papéis separados: quem constrói não é quem testa nem quem revisa a segurança |

## 2. Desenhar e revisar com os agentes

| # | Contexto | Prompt | O que saiu |
|---|---|---|---|
| 5 | Sessão principal → agente de automação | "Desenhe o fluxo da versão final no Power Automate: as ações, as expressões com exemplos do kit, as alternativas descartadas, as premissas e as limitações. Confirme ações, conectores e limites na documentação oficial da Microsoft, cite as fontes e marque como 'a confirmar no tenant' o que não puder confirmar." | Desenho da versão final, base dos requisitos da página técnica |
| 6 | Sessão principal → agente de testes | "Calcule o resultado esperado a partir dos `.eml` e dos ZIPs do kit, sem olhar a solução, e inclua casos que o kit não traz. Reporte as falhas sem corrigi-las e nunca marque como aprovado o que não rodou." | Resultado esperado do kit, calculado à parte: 8 links → 6 baixados, 1 expirado, 1 suspeito |
| 7 | Sessão principal → agente de segurança | "Revise, só com leitura, o desenho da versão final pelo OWASP Top 10:2025. Para cada achado, traga o cenário, a severidade, a correção e se ele está confirmado ou é só plausível. Aponte o maior risco da proposta." | 17 achados. O maior risco: a extração de um ZIP malicioso |
| 8 | A automação e os testes divergiram: `cliente.crm.example.` (com ponto final) era aceito por um e suspeito para o outro. Sessão principal → agentes | "Aceitem só o host exato da lista permitida, sem diferenciar maiúsculas. Qualquer outra grafia, inclusive com ponto final, é suspeita." | Regra adotada também no fluxo |
| 9 | A revisão de segurança trouxe 17 achados. Sessão principal → agente de automação | "Corrija os achados por ordem de prioridade, sem quebrar o resultado do kit." | Lista de extensões permitidas, quarentena, limites, id mascarado nos logs e aviso de dígito verificador, hoje requisitos da página técnica |
| 10 | A revisão notou que o dígito verificador do processo do kit não confere. Sessão principal → agentes | "Quando o dígito verificador não conferir, avisem o advogado, mas não rejeitem o e-mail." | Requisito da página técnica |

## 3. Montar, testar e fechar no Power Automate

| # | Contexto | Prompt | O que saiu |
|---|---|---|---|
| 11 | Eu → sessão principal | "Quero o e-mail de resumo para o advogado mais visual, com a tabela em HTML. Use a fonte e a paleta de cores do site do escritório." | Uma ação que aplica estilos à tabela do resumo e o corpo do e-mail em HTML: faixa com o caso, contadores de links, baixados, expirados e suspeitos e a situação de cada link em cores. Só estilos inline, porque o Outlook ignora boa parte do CSS, e contraste das cores conferido |
| 12 | Eu → sessão principal, que repassou ao agente de automação | "Vou montar o fluxo no Power Automate, porque tenho a licença corporativa. Faça o passo a passo. Lembre que vou mandar o fluxo exportado para o avaliador, então ele também precisa conseguir rodar." | Um **protótipo** pequeno, não a versão final: ZIPs do servidor simulado numa pasta do OneDrive e os valores do tenant numa única ação. Antes do fluxo, uma sondagem de 9 ações para confirmar o que a documentação do OneDrive não diz |
| 13 | Eu → sessão principal | "Gere o pacote .zip do fluxo para eu importar no Power Automate. Depois, vou conferindo os parâmetros com você." | Pacote gerado a partir das expressões já conferidas e executado fora do tenant com os e-mails do kit antes da importação |
| 14 | Nomes técnicos no fluxo, difíceis de ler. Eu → sessão principal | "No fluxo principal, dê às ações nomes autoexplicativos, que digam o que cada etapa faz. Comece sempre pelo verbo no infinitivo: extrair, validar, enviar..." | Todas as ações renomeadas, com as expressões que dependem delas |
| 15 | Primeira execução no tenant: os números saíram certos, mas o caso foi para `_a-classificar`. Eu → sessão principal | "O caso foi para `_a-classificar`, mas o assunto parece correto na tela. Será que é diferença entre maiúscula e minúscula?" e, depois de conferir a saída da etapa que extrai o usuário: "Ela saiu vazia." | Causa: espaço não separável (U+00A0) no assunto, igual ao comum na tela. Sintoma reproduzido fora do tenant, duas expressões corrigidas e o mesmo e-mail reprocessado com sucesso |
| 16 | Eu → sessão principal | "Na entrega final do case, o foco é o Power Automate, porque eles disseram que o ecossistema deles é Microsoft." | O fluxo virou o protótipo, e o README e a página técnica foram organizados em torno dele |
| 17 | O fluxo ainda não tinha passado pela revisão de segurança. Eu → sessão principal | "Peça ao agente de segurança que analise o fluxo do Power Automate pelo OWASP Top 10." e, diante dos achados: "Corrija." | 12 achados. O principal, um anexo que sumia do resumo, foi reproduzido em simulação, corrigido em três ações e testado no tenant com um sexto anexo. Os demais viraram limitação declarada ou item da versão final |
| 18 | Eu → sessão principal | "Quero fazer um vídeo curto da automação rodando, já que o case pede prints ou vídeo. Eu rodo o teste no tenant; grave a tela, corte as esperas, cubra os dados pessoais e coloque legendas." | O vídeo de 1 minuto em `power-automate/evidencias/` |

## 4. Onde a IA ajudou e onde discordei dela

A IA acelerou a leitura do kit, as expressões do fluxo, os testes e a revisão de segurança. Discordei dela em três pontos: não priorizava o Power Automate, e mudei o foco para ele, porque o escritório usa Microsoft 365; dava nomes técnicos às ações, e pedi verbos que explicassem cada etapa; e subiu arquivos demais para o Git. Ela também falhou: a simulação passou, mas no teste real o caso foi para a pasta errada. Conferi no histórico que um campo saía vazio, e daí veio a correção.
