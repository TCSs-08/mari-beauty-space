# Mari Beauty Space

Site oficial do Mari Beauty Space — cílios, sobrancelhas e maquiagem.
Agendamento online com pagamento no Pix para garantir o horário (agenda InfinitePay).

Instagram: @maribeautyspace_ · WhatsApp: 21 97996-2217
Rua André Rocha, 2999 — Curicica, Rio de Janeiro · Seg a sáb, 8h às 19h

## Como editar e gerar

- `template.html` é a fonte. As fotos entram pelos placeholders `{{IMG:nome.jpg}}`.
- `assets/uris.json` guarda cada foto como data-URI (base64), porque a publicação
  aceita só arquivos de texto — por isso o `index.html` final tem ~1,5 MB.
- Para gerar: substituir cada `{{IMG:nome}}` pelo valor correspondente em
  `assets/uris.json` e salvar como `index.html` (e uma cópia de prévia, se quiser).
- Fotos reaproveitadas em mais de uma seção usam `data-copiar="#id"` e o JS
  copia o `src` da imagem original, sem duplicar o base64 no arquivo.

## Estrutura (v5, 12/12/2026)

Redesign editorial premium estilo "biosite" de estética (referência: site da
Dra. Laura Beatriz), a pedido do Thiago, que achou a v2–v4 amadora pelo excesso
de enfeites. Paleta bege claríssimo/off-white, marrom café e dourado suave;
Cinzel (serifada clássica em caixa-alta espaçada) nos títulos, nome da
Mariana, cards biosite e nomes de procedimentos; Great Vibes nos detalhes
em script (assinatura sobre a foto, palavras de destaque, numerais dos
passos); Cormorant Garamond itálica na frase/depoimentos/preços e Jost leve
no corpo. Preloader segue em Playfair Display, como aprovado.
(Fontes revertidas ao padrão da prévia v9 em 12/12 noite, a pedido do
Thiago — Italiana e Pinyon Script testadas nas v10/v11 foram descartadas.) Removidos: seções pretas pesadas, pinça 3D, palavra gigante,
marquee, cursor customizado, tilt 3D e botões magnéticos.

1. Preloader aprovado pelo Thiago, mantido exatamente: monograma MB + linha
   dourada desenhando + contador.
2. Layout em duas colunas no desktop: esquerda rola o conteúdo; direita foto
   grande fixa (sticky, altura total) com crossfade lento entre 4 fotos da
   Mariana (retrato, aplicando cílios, maquiando, logo do estúdio) e assinatura
   em script. No mobile, a foto vai para o topo (hero) e o conteúdo abaixo.
3. Perfil: foto circular, monograma MB, "Mariana Marília",
   "Lash & Brow & Makeup Artist", @maribeautyspace_, botão Agendar horário e
   estatísticas discretas (800+ clientes atendidas · 2 anos de experiência).
4. Cards grandes estilo biosite (foto à direita, título em Cinzel com palavra de destaque em script dourada) para Cílios, Sobrancelhas e Maquiagem, levando às seções.
5. Procedimentos em lista editorial limpa, agrupados por categoria, com
   miniatura, descrição, preço, valor para garantir o horário e botão Agendar
   em cada um (12 itens; tabela de sinais abaixo).
6. Como funciona (4 passos, pagamento no Pix), Sobre a Mari, feedbacks das
   clientes e dúvidas frequentes (acordeão).
7. Card final de agendamento + rodapé com endereço, horários, Instagram,
   WhatsApp e "Como chegar".

## Tabela de preços e sinais (12/12/2026)

| Procedimento | Preço | Para garantir o horário |
|---|---|---|
| Fox Eyes | R$ 160 | sinal de R$ 64 |
| Volume Egípcio | R$ 160 | sinal de R$ 64 |
| Volume Brasileiro | R$ 160 | sinal de R$ 64 |
| Volume Glam | R$ 160 | sinal de R$ 64 |
| Volume Marrom | R$ 160 | sinal de R$ 64 |
| Lash Lifting | R$ 100 | sinal de R$ 40 |
| Remoção de extensão | R$ 40 | pagamento integral no agendamento |
| Design personalizado | R$ 40 | pagamento integral no agendamento |
| Designer com Henna | R$ 55 | sinal de R$ 40 |
| Brow Lamination | R$ 120 | sinal de R$ 48 |
| Maquiagem | R$ 240 | sinal de R$ 120 |
| Depilação do buço | R$ 20 | pagamento integral no agendamento |

Nos procedimentos com sinal, o restante é pago no dia do atendimento.

Mantidos: assistente de IA guiada, barra CTA mobile discreta, botão flutuante
de WhatsApp (desktop), meta/OG tags e favicon. Animações apenas fade/slide
suaves ao rolar e o crossfade das fotos fixas.

Todos os botões Agendar apontam para a agenda da InfinitePay:
https://loja.infinitepay.io/booking/jacinto-fernandes

Publicação no GitHub Pages (tcss-08.github.io/mari-beauty-space) só após
aprovação do Thiago na prévia.
