# Fluxo no Power Automate

O protótipo do case: um cloud flow de 69 ações que rodou num tenant Microsoft 365 com os dois e-mails do kit.
Usa só conectores padrão: Office 365 Outlook e OneDrive for Business. O escritório já trabalha nesse ambiente,
por isso a escolha.

- **Fluxo exportado:** [`subsidios-links-crm.zip`](subsidios-links-crm.zip)
- **Vídeo:** [`video-fluxo-funcionando.mp4`](evidencias/video-fluxo-funcionando.mp4), 1 min 6 s, sem áudio: do envio do e-mail aos arquivos na pasta
- **Prints:** [`evidencias/`](evidencias/)

## Por que o protótipo é assim

O caminho é o mesmo nas duas versões: o cliente envia o e-mail com os anexos `.html` ao advogado, o advogado encaminha, o
fluxo baixa os ZIPs do CRM e grava os documentos na pasta do caso. O protótipo troca só as pontas:

| | Versão final | Protótipo |
|---|---|---|
| Caixa que recebe o encaminhamento | Caixa compartilhada | A do próprio usuário. No teste, o e-mail foi enviado para a própria caixa, simulando o encaminhamento |
| Pasta do caso | Biblioteca do SharePoint | Pasta no OneDrive |
| CRM | HTTP GET em `https://<host permitido>/sfc/p/<id>` (conector *premium*) | Pasta `CRM-simulado` no OneDrive, com os ZIPs do servidor simulado, como o enunciado sugere |

O motivo: o protótipo usa só conectores padrão, Outlook e OneDrive. A licença do Microsoft 365 basta, e nada depende do
administrador do tenant, que é quem cria a caixa compartilhada e, conforme as regras do tenant, o site do SharePoint. Assim,
quem avalia pode importar o fluxo na própria conta.

A lógica do meio não muda. Para ligar ao CRM real, só a ação **Baixar ZIP do CRM** muda. Falta confirmar no tenant que o
HTTP GET não segue redirecionamento para outro host, e o download por HTTP não foi testado.

## O que o fluxo faz

1. **Recebe** o e-mail com "Subsídios" no assunto e anexo, e **encerra** se o remetente não é do domínio configurado.
2. **Extrai** do assunto o nº do processo ou, na falta dele, o do usuário. Sem nenhum dos dois, o caso vai para `_a-classificar`.
3. **Extrai** todos os links de cada anexo `.html` e **valida** cada um (https, host exato, caminho e id) antes de
   qualquer acesso.
4. Para cada link válido: **verifica** se já foi baixado, **baixa** o ZIP, **valida** a assinatura e **extrai** numa
   pasta própria, sem sobrescrever.
5. **Envia** o resumo ao advogado e **salva** um manifesto na pasta do caso.

## O que foi testado no tenant

| Teste | Resultado | Print |
|---|---|---|
| E-mail 01 | 6 links: 4 baixados, 1 expirado, 1 suspeito | [resumo](evidencias/2-email-01-resumo.png) · [pastas](evidencias/4-onedrive-pastas.png) |
| Link expirado | O ZIP dá *NotFound*, o link é registrado como expirado e o laço segue | [execução](evidencias/3-email-01-link-expirado.png) |
| Link suspeito | Nunca é lido, mesmo com um ZIP de mesmo id colocado de propósito na pasta do CRM simulado: `_zips` tem 10 arquivos (4 + 4 + 2) | [pastas](evidencias/4-onedrive-pastas.png) |
| E-mail 02 | 2 links, 2 baixados, na pasta do usuário | [resumo](evidencias/5-email-02-resumo.png) |
| Reenvio do e-mail 01 | 0 baixados, 4 já baixados, nada regravado | [resumo](evidencias/6-reenvio-sem-duplicar.png) |
| Anexos do e-mail 01 e mais um, com link em aspas simples, em outro usuário | 7 links: 4 baixados, 1 expirado, 2 suspeitos. O anexo fora do padrão aparece no resumo | [resumo](evidencias/8-anexo-sem-link-reconhecido.png) · [vídeo](evidencias/video-fluxo-funcionando.mp4) |
| Comportamento do OneDrive | A extração cria a pasta de destino e recusa sobrescrever; arquivo ausente dá 404 | [sondagem](evidencias/7-sondagem-onedrive.png) |

**O que o teste real mostrou e a simulação não previa:** antes de importar, as expressões do pacote foram executadas fora
do tenant com os e-mails do kit, e tudo passou. No primeiro envio real, o assunto chegou com espaços não separáveis
(U+00A0), iguais aos comuns na tela. O fluxo não achou o processo e mandou o caso para
`_a-classificar` (a pasta aparece no print do OneDrive). Corrigi a leitura do assunto e reprocessei o mesmo e-mail.

**O que a revisão de segurança mostrou:** um anexo com o link em outro formato sumia do resumo, com a execução verde: o link
expiraria sem ninguém saber. Agora ele sai como suspeito, para conferência. Corrigi também duas mensagens de erro que
prometiam o que o fluxo não faz. O teste do sexto anexo é posterior a essa correção; os demais foram feitos antes e
repetidos no tenant na versão corrigida, já com o resumo no visual novo, com os mesmos resultados.

## Como importar (opcional)

1. No OneDrive, crie `CRM-simulado` (com os 6 ZIPs de `servidor_simulado/arquivos` do kit) e `Subsidios/_zips`.
2. Em *Meus fluxos › Importar › Importar pacote (herdado)*, envie o `.zip`, escolha *Criar como novo* e
   selecione as suas conexões de Outlook e OneDrive.
3. Na ação **Definir configurações**, troque `dominios_remetente` (o domínio do seu e-mail, em minúsculas) e
   `email_aviso`. Salve e ligue o fluxo.
4. Envie para você mesmo um e-mail com o assunto e os anexos `.html` de um dos e-mails do kit.

O pacote foi exportado depois dos testes. Antes de publicar, troquei o título, o e-mail, o domínio e os
identificadores da conta por valores de exemplo, e cobri os dados pessoais nos prints e no vídeo. A lógica não mudou.

## O que muda na versão final

Além da caixa compartilhada e do SharePoint, a versão final tem quarentena por tipo de arquivo, alertas à TI e o teste
da extração com ZIPs hostis, que é o maior risco da proposta. Os motivos estão na [página técnica](../entrega/pagina-tecnica.docx).

O que este fluxo ainda não cobre:

- Não confere o dígito verificador do processo (o do kit está errado) nem o conteúdo do ZIP: um executável iria para a
  pasta do caso. As duas conferências são requisitos da versão final.
- Só lê `href` com aspas duplas, como no kit. Um anexo em outro formato sai como suspeito, mas, se ele misturar os dois
  formatos, só os links com aspas duplas aparecem.
- Se a extração quebrar no meio, o resumo mostra "erro" e pede para apagar a pasta do link antes de reenviar; sem isso, o
  reenvio mostraria "já baixado". Na versão final, a extração vai para uma pasta temporária e só é movida no fim.
- O assunto define a pasta do caso, sem checar se o processo existe.
- Remetente de fora do domínio é recusado sem aviso: só o histórico da execução mostra.
- O histórico guarda os links completos por 28 dias, e as cópias em `_zips` não têm prazo de descarte.
