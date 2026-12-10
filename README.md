# Belle Odontologia · site MVP v1

HTML + CSS + JS puro, sem build. Abre com duplo clique ou sobe na Vercel arrastando a pasta `site/`.
Base: estrutura do site v2 da Salud (mesmo código, tokens e conteúdo trocados).

## Editar rápido
- WhatsApp: `js/main.js`, constante `WA` e objeto `MSG`
- Depoimentos do portal: array `VOICES` em `js/main.js`
- Rostos da assinatura: array `FACES` (com 8 ou mais rostos autorizados, a sequência completa liga sozinha)
- Tratamentos: objeto `TREAT` em `js/main.js` (casos antes e depois: 4º item de cada linha)
- Cores: `:root` em `css/style.css`

## O que entrou
| Seção | Material |
|---|---|
| Hero | Corte de IMG_3023 (letreiro e fachada) + IMG_3019 (abraços), sem trechos com legenda |
| Cuidado de perto | IMG_3019 (espelho) |
| Depoimentos | William (3018), A realização de um sonho (3019), Silene e família (3025) |
| Dra. Sâmya | Quadro do vídeo 3018 |
| Tratamentos | Os 5 da Salud como ponto de partida, com quadros dos vídeos da Belle |
| Avaliações | Só o botão para o Google (sem avaliações reais ainda) |

## Ficou de fora de propósito
- IMG_3020 (prefeito com criança) e IMG_3024 (menor de idade): dependem de decisão e autorização
- IMG_3021: tem cena de procedimento (Res. CFO 196/2019, Art. 3º)
- Assinatura de rostos em círculo: precisa de 8 rostos autorizados
- Quiz sem menção a sedação (não sabemos se a Belle oferece)

## Pendências antes de publicar
- [ ] `noindex` no `<head>` (remover na publicação)
- [ ] CRO da responsável técnica (CRO-MG) no rodapé, nos depoimentos e no painel de tratamento
- [ ] Confirmar quem é a RT da Belle (Dra. Sâmya ou Dra. Letícia)
- [ ] Lista real de tratamentos
- [ ] Prêmio: nome completo, entidade e ano ("Top of Mi..." na bio)
- [ ] 8 avaliações reais do Google + nota e total
- [ ] Logo em vetor (o PNG atual foi extraído de um print)
- [ ] Equipe aparece ou só a Dra.? (regra da Salud: só a Dra.)
- [ ] Domínio: belleodontologiamutum.com.br
- [ ] Bio da Dra. aprovada por ela
