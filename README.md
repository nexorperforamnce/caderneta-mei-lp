# Caderneta do MEI — página de vendas

Página de vendas do aplicativo **Caderneta do MEI**, feita pela Nexor Marketing em dezembro de 2026.
É o segundo braço do teste de tráfego: o primeiro é o quiz em
https://inlead.digital/mei-v2-para-onde-vai-seu-dinheiro

**Página online (abre como link):** https://nexorperforamnce.github.io/caderneta-mei-lp/

> **Repositório público.** Qualquer pessoa com o endereço consegue abrir a página. O `robots.txt`
> pede para os buscadores não indexarem, mas isso não impede o acesso direto. Não há nada do
> conteúdo pago do aplicativo aqui — só o material de venda.

## O que a página tem

1. **Topo** — a dor ("Seu dinheiro foi e você nem viu"), o vídeo do app e o primeiro CTA
2. **Como é hoje × Com a Caderneta** — o contraste que explica o problema sem culpar o leitor
3. **Três passos** — lançar, organizar, enxergar, cada um com a tela correspondente
4. **85 respostas em 13 módulos** — o conteúdo escrito por contador que vem junto
5. **Autoridade** — quem desenvolveu
6. **Oferta** — R$ 19,90 por mês, o que está incluso e o aviso de cobrança recorrente
7. **Dúvidas** — as cinco objeções mais comuns
8. **Rodapé** — aviso de que não substitui orientação contábil

## Detalhes técnicos

- Arquivo único, sem dependência além da fonte Inter e do player do YouTube. Nenhuma imagem.
- As telas do aplicativo **não são capturas**: são HTML e CSS, para ficarem nítidas em qualquer
  tela. Se o visual do aplicativo mudar, elas precisam ser atualizadas aqui também.
- O vídeo só carrega em `http`/`https`. Abrir o arquivo direto do disco faz o YouTube recusar
  o embed com erro 153. Para rodar localmente: `python -m http.server 8777`.

## Antes de divulgar

- [ ] Trocar os `href="#checkout"` pela URL real do pagamento (marcados com a classe `.cta`)
- [ ] Completar o rodapé: razão social, CNPJ, e-mail de contato, Termos de Uso e Política de Privacidade
- [ ] Instalar o Pixel do Meta / GTM antes do `</head>`
- [ ] Validar com a contabilidade as afirmações sobre limite de faturamento e nota fiscal

Não há seção de depoimento de propósito: ainda não existe depoimento real coletado.
