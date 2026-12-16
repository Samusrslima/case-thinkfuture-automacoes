# Premissas e perguntas

O case pede: quando faltar informação, assumir uma premissa, registrar e seguir. Cada premissa
abaixo responde a uma pergunta que faríamos ao time antes de começar.

## Perguntas que faríamos antes de começar

1. Onde fica a "pasta do processo" hoje: SharePoint ou file server?
2. Há uma caixa compartilhada para receber os encaminhamentos, ou cada advogado encaminha para um
   agente pessoal? Quem pode enviar para ela?
3. Por quanto tempo os links do CRM ficam válidos? O cliente reenvia quando expira?
4. O CRM real devolve o ZIP direto ou uma página de download? Responde 404 ou 200 com página de
   erro quando expira?
5. Quais domínios o cliente usa para os links? Há mais de um? Eles mudam?
6. Um e-mail sempre se refere a um único caso? O usuário (ex.: 90417) sempre tem um único processo?
7. Qual o volume (e-mails/dia, tamanho dos ZIPs) e quais licenças do Power Automate o escritório tem?
8. Há política de retenção e classificação para dados pessoais desses subsídios (LGPD)?

## Premissas adotadas

| # | Premissa |
|---|---|
| P1 | Uma **caixa compartilhada dedicada** no M365 recebe os encaminhamentos. No protótipo, a caixa do próprio usuário, filtrando o assunto "Subsídios" |
| P2 | Destino: **biblioteca SharePoint** com uma pasta por caso. No protótipo, uma pasta no OneDrive |
| P3 | Domínio permitido: exatamente `cliente.crm.example`, HTTPS, caminho `/sfc/p/<id alfanumérico>` |
| P4 | Chave da pasta: nº CNJ quando houver; senão `usuario-<n>`; senão `_a-classificar` |
| P5 | Só remetentes do domínio do escritório podem acionar |
| P6 | Encaminhamento normal (anexos preservados) é o padrão. O conector do Outlook não suporta *item attachments* ("encaminhar como anexo"), então o fluxo responde pedindo o encaminhamento normal |
| P7 | 404/410 = expirado; 200 sem assinatura `PK` = resposta inesperada: não extrair (na versão final, quarentena) |
| P8 | Limites da versão final: ZIP ≤ 50 MB, ≤ 500 arquivos, ≤ 200 MB descompactado |
| P9 | Reenvio do mesmo e-mail não baixa de novo. No protótipo, se a pasta do link já existe no caso, ele sai como "já baixado"; na versão final, uma lista de controle registra o que já foi baixado |
| P10 | Nada é apagado ou sobrescrito pela automação |
| P11 | O manifesto completo fica na pasta do caso, com o mesmo acesso dos documentos. Na versão final, os logs guardam só o host e o id mascarado do link |
