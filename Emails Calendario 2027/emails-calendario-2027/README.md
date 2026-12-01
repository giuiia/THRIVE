# E-mails · Calendário Hoteleiro 2027 (Thrive)

Padrão: skill de e-mails RD (estrutura da Alto de Monte Verde) com as cores da Thrive.

## Assunto e pré-header (configurar no RD, não vão no HTML)

| | E-mail 1: Lançamento | E-mail 2: Lembrete |
|---|---|---|
| Envio | Dia 0, base completa de hotelaria | Dia 10, só quem não abriu ou não clicou no E-mail 1 (excluir quem tem a tag calendario-hoteleiro-2027) |
| Remetente | Paulinha \| Thrive Group | Paulinha \| Thrive Group |
| Assunto A | Seu calendário de 2027 chegou (e é grátis) | O Carnaval de 2027 já começou (para quem vende) |
| Assunto B | Quais feriados vão encher seu hotel em 2027? | Seu pacote de Carnaval já está no ar? |
| Pré-header | Feriados, emendas e o que preparar em cada mês, num material só. | E a Páscoa chega cedo em 2027. Veja quando divulgar cada feriadão. |

## Como subir no GitHub (repositório THRIVE)

1. A pasta `emails-calendario-2027` já existe no repositório. NÃO arraste a pasta inteira de novo (cria pasta dentro de pasta).
2. Abra `emails-calendario-2027/images` no GitHub e suba o CONTEÚDO da pasta `images` daqui (Add file > Upload files).
3. Abra `emails-calendario-2027` e suba a pasta `emails` daqui.
4. Confira se as imagens abrem direto no navegador:
   - https://raw.githubusercontent.com/giuiia/THRIVE/main/emails-calendario-2027/images/logo-header.png
   - https://raw.githubusercontent.com/giuiia/THRIVE/main/emails-calendario-2027/images/banner-calendario-2027-web.jpg
   - https://raw.githubusercontent.com/giuiia/THRIVE/main/emails-calendario-2027/images/tabela-feriadoes.png

## No RD

- Cole o HTML de `emails/` no editor HTML. Sem link manual de descadastro: o RD insere sozinho.
- Botões levam para https://vip.thrivegroupbr.com.br/calendario2027 com UTMs (utm_content=email1 / email2).
- Envie um teste antes de disparar.
