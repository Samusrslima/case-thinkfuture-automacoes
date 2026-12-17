# Case ThinkFuture · Desenvolvedor de Automações

Download em lote dos links recebidos por e-mail: o advogado encaminha o e-mail "Subsídios" e os
documentos aparecem organizados na pasta do caso, com um resumo do que chegou, do que expirou e do
que é suspeito.

O protótipo é um **fluxo do Power Automate**: o escritório já trabalha em Microsoft 365, então e-mail, arquivos e
permissões ficam no mesmo ambiente, sem servidor novo para manter. O protótipo usa a caixa do próprio usuário e o OneDrive,
para rodar só com conectores padrão; a versão final usa caixa compartilhada e SharePoint
([por quê](power-automate/README.md#por-que-o-protótipo-é-assim)).

| O que o case pede | Onde está |
|---|---|
| Protótipo: fluxo exportado, vídeo, prints e README | [`power-automate/`](power-automate/): cloud flow de 69 ações, rodado num tenant M365 com os e-mails do kit ([vídeo de 1 min](power-automate/evidencias/video-fluxo-funcionando.mp4)) |
| Página para o time de desenvolvimento: requisitos, limitações, dependências e onde não automatizaria | [`entrega/pagina-tecnica.docx`](entrega/pagina-tecnica.docx), seções 2 a 5 |
| Elementos obrigatórios: perguntas, o que descartei, maior risco e como conferi | Página técnica, seções 6 a 9; perguntas e premissas em detalhe em [`analise/premissas-e-perguntas.md`](analise/premissas-e-perguntas.md) |
| Prompts de IA e as cinco linhas sobre onde ajudou e onde discordei | [`prompts/registro.md`](prompts/registro.md); as cinco linhas estão na seção 10 da página e na [seção 4 do registro](prompts/registro.md#4-onde-a-ia-ajudou-e-onde-discordei-dela) |

**Observação:** o case não pede, mas decidi desenhar antes da solução o
[fluxo do problema](analise/fluxo-do-problema.png) (AS-IS): o trabalho manual de hoje, passo a passo, com os pontos de
dor. Foi ele que mostrou onde a automação entra e pode ajudar os advogados.

## Como rodar

Importe [`subsidios-links-crm.zip`](power-automate/subsidios-links-crm.zip) no Power Automate e ajuste uma única ação de
configuração. O passo a passo está em [`power-automate/README.md`](power-automate/README.md#como-importar-opcional).

Sem um tenant à mão, o [vídeo](power-automate/evidencias/video-fluxo-funcionando.mp4) e os
[prints](power-automate/evidencias/) mostram a execução.

## O que testei

Num tenant real, com os e-mails do kit: **8 links → 6 baixados, 1 expirado, 1 suspeito.**

| Teste | Resultado |
|---|---|
| E-mail 01 | 6 links: 4 baixados, 1 expirado, 1 suspeito (nunca acessado) |
| E-mail 02 | 2 links, 2 baixados, na pasta do usuário |
| Reenvio do e-mail 01 | 0 baixados, 4 já baixados, nada regravado |
| Anexos do e-mail 01 e mais um, com link fora do padrão | 7 links: 4 baixados, 1 expirado, 2 suspeitos; o anexo não some do resumo |

Dois erros apareceram e foram corrigidos:

- **No teste real:** o assunto chegou com espaços não separáveis (U+00A0), e o caso foi para a pasta errada.
- **Na revisão de segurança:** um anexo com o link fora do padrão sumia do resumo.

**O que não testei:** o download por HTTP, o redirecionamento e um ZIP malicioso. O fluxo lê os ZIPs do kit numa pasta do
OneDrive, como o enunciado sugere. Os três são os primeiros testes da versão final.

Os detalhes e os prints estão em [`power-automate/README.md`](power-automate/README.md#o-que-foi-testado-no-tenant).

## Sugestão de melhoria: integração com o CRM do cliente

Hoje a informação faz um caminho longo: CRM do cliente → e-mail → anexo HTML → link → ZIP. Cada etapa pode falhar: o
advogado esquece de encaminhar, o link expira, o domínio é falso, o assunto vem sem o número do processo.

Uma evolução seria integrar direto com o CRM do cliente. Um evento no CRM, como "subsídios compartilhados para o processo
X", dispara o fluxo, por webhook ou, se o CRM não tiver, por consulta periódica à API. Os dados chegam padronizados, com o
número do processo e a lista de arquivos.

- **Deixa de existir:** o encaminhamento pelo advogado, a leitura dos anexos HTML, o risco de link falso e o caso sem número
  do processo.
- **Continua:** as checagens do ZIP, a lista de controle contra duplicados e os alertas para a TI, porque os arquivos ainda
  vêm de fora.
- **Depende do cliente:** o CRM é dele. A TI do cliente precisa liberar a API ou o webhook e um usuário de integração que só
  leia o que foi compartilhado, com acordo formal (LGPD). Seria uma integração por cliente, começando pelos de maior volume;
  o fluxo por e-mail continua para os demais.

## Uso de IA

Montei no Claude Code um time de quatro agentes especialistas, orquestrados pela sessão principal:

- **Fluxogramas:** desenha o problema (AS-IS) antes da solução (TO-BE).
- **Automação:** constrói.
- **Testes:** calcula o resultado esperado por conta própria e tenta quebrar a solução.
- **Segurança:** revisa pelo OWASP Top 10:2025, só com leitura.

Quem constrói não aprova o próprio trabalho. O diagrama do time, as decisões e os principais achados estão em
[`prompts/registro.md`](prompts/registro.md#como-montei-o-time-de-agentes). Cada decisão de fundo foi revisada e assumida por
mim.
