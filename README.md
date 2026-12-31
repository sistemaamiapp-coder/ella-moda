# Ella Moda · Moda feminina e masculina

Loja online da Ella Moda: vestidos, conjuntos, blusas e tricôs, calças e saias, linha masculina e acessórios. Catálogo com fotos, seleção de tamanho e cor, serviços extras (ajuste de barra, embalagem para presente), carrinho, checkout com entrega ou retirada, cupons, acompanhamento de pedidos e painel administrativo.

Sistema irmão do Guido's Gourmet e do Doce Encanto — mesma arquitetura, identidade visual e catálogo próprios.

## Endereços

- **https://ella-moda.pages.dev** — endereço principal (Cloudflare Pages)
- https://sistemaamiapp-coder.github.io/ella-moda/ — espelho no GitHub Pages

Os dois servem exatamente os mesmos arquivos e falam com o mesmo banco. O painel fica em `/#/admin` e o controle do site em `/controle/` de qualquer um dos dois.

## Acesso ao painel

- Endereço: `#/admin` (botão "Área do administrador" no rodapé da loja)
- Senha inicial: `1234` — troque em **Configurações › Segurança** por qualquer senha de 4 a 64 caracteres (letras, números e símbolos)

## O que o painel oferece

- **Visão geral**: faturamento, pedidos, ticket médio, peças vendidas, gráfico da semana e mais vendidos
- **Pedidos**: quadro por status (novo → separando peças → pronto → em rota → concluído), impressão de comanda
- **Catálogo**: criar, editar, pausar e excluir peças, com grade de tamanhos (com acréscimo por tamanho), cores e serviços extras
- **Categorias**: criar, renomear, escolher o ícone e reordenar as seções da loja
- **Cupons**: percentual, valor fixo ou frete grátis, com validade, pedido mínimo e limite de uso
- **Relatórios**: período personalizável com exportação em CSV, Excel e PDF
- **Avaliações**: moderação dos comentários das clientes
- **Mídias**: enviar fotos e vídeos do lookbook, com legenda, ordem, visibilidade e exclusão
- **Configurações**: identidade da loja, horários, entrega, pagamentos e segurança

Não há tela de backup nem campos de tempo de preparo: tudo é salvo sozinho no banco online, e o chip **Nuvem conectada / Modo local** na barra do painel mostra o estado da sincronização.

## Desligar e religar o site

Página `/controle/` — a mesma do Guido's Gourmet e das outras lojas. **Não há nenhum link para ela dentro da loja ou do painel**: só chega quem conhece o endereço e tem a conta do Supabase.

1. Abra `https://ella-moda.pages.dev/controle/` (ou o mesmo caminho no endereço do GitHub).
2. Entre com o e-mail `sistemaamiapp@gmail.com` e a senha daquela conta no Supabase (não é a senha do painel).
3. Use **Desligar o site** ou **Religar o site**.

Desligar bloqueia o catálogo e os pedidos em todos os aparelhos na hora; a loja mostra um aviso de "fora do ar" e o painel recusa entradas novas. **Nada é apagado**: ao religar, tudo volta exatamente como estava. O login continua funcionando para religar.

A trava é feita no banco, não na interface: a função `em_toggle_site` é `security definer`, só aceita execução de quem está autenticado e compara o e-mail do token com `em_private.admin_email`. Alguém que descubra a URL e tente chamar a API direto recebe `nao_autenticado` ou `sem_permissao`.

## Banco online (Supabase)

Pedidos, catálogo, cupons, avaliações e mídias ficam sincronizados na nuvem e aparecem em qualquer aparelho. Se a conexão falhar, o site continua funcionando no modo local daquele navegador.

O banco é o projeto Supabase compartilhado dos sistemas da casa (reference ID `obrptfxagnzwhshgljjr`). As tabelas e funções da Ella usam o prefixo `em_` e o bucket `em-media`, então nada se mistura com as outras lojas.

Para ativar (uma única vez):

1. Entre em <https://supabase.com/dashboard> com a conta `werleyvenceslau17@gmail.com`.
2. Se o projeto estiver pausado, abra a lista de projetos e clique em **Restaurar projeto** (no painel em português o botão aparece como "Projeto de currículo" / *Restore*). Um projeto parado não responde a nenhuma requisição — é isso que faz o site ficar em "Modo local".
3. Vá em **SQL Editor → New query**, cole todo o conteúdo de `scripts/em-setup.sql` e clique em **Run**.
4. Abra a loja, entre no painel com a senha `1234` e o catálogo inicial será publicado automaticamente na nuvem.

A senha é conferida no servidor, então vale para todos os aparelhos. Aceita de 4 a 64 caracteres de qualquer tipo; o campo tem um olho para conferir o que foi digitado.

## Lookbook

A seção **As peças em movimento** abre a página inicial, antes do catálogo, em um carrossel horizontal centralizado: toque em um cartão para assistir o vídeo (ou abrir a foto) em tela cheia. O painel, na aba **Mídias**, permite enviar arquivos direto do aparelho, escrever a legenda, reordenar, esconder da vitrine ou excluir.

- Formatos aceitos: MP4, WebM, JPG, PNG e WebP, até 19 MB por arquivo e 30 itens no total
- Fotos grandes são reduzidas no navegador antes do envio; vídeos ganham uma capa automática
- Os arquivos ficam no Supabase Storage (bucket `em-media`, pasta `ella/`) e a lista é sincronizada na nuvem

A exclusão de arquivos passa pela Storage API com uma política restrita à pasta `ella/` — o Supabase bloqueia `DELETE` direto nas tabelas de storage (erro 42501).

## Catálogo inicial

Dezesseis peças com fotos próprias: vestidos (linho, cetim, floral), conjuntos e macacão, blusas e tricôs, calças e saias, linha masculina (camisa polo, camisa oversized, camiseta pima, calça jeans) e acessórios. Cada peça traz a grade de tamanhos da linha, as cores disponíveis com amostra de cor e os serviços extras.

## Paleta

Rosa empoeirado `#c08b93` / `#9d5c66`, dourado `#d9a441` / `#b8862f`, carvão rosado `#2c2426` sobre creme `#fbf5f1`. Os tokens ficam em `:root` no `styles.css`; `theme.css` traz a camada visual da marca. Títulos e preços em Playfair Display, interface em Inter.

## Como publicar alterações

Qualquer alteração enviada para a branch `main` é publicada automaticamente pelo **GitHub Pages**. Basta fazer commit e `git push`.

O endereço **ella-moda.pages.dev** é um projeto Cloudflare Pages chamado `ella-moda` (conta `sistemaamiapp@gmail.com`). Ele é atualizado com um deploy da pasta:

```
npx wrangler pages deploy . --project-name=ella-moda --branch=main
```

Para que o Cloudflare também publique sozinho a cada push, conecte o repositório no painel do Cloudflare Pages (Workers & Pages › ella-moda › Settings › Build & deployments › Connect to Git). Enquanto isso não for feito, o GitHub Pages é o link sempre atualizado e o `pages.dev` recebe o mesmo conteúdo no deploy seguinte.

## Tecnologia

Site estático (HTML, CSS e JavaScript puro), sem build, com banco online no Supabase para pedidos, catálogo, avaliações e mídias. O carrinho, os favoritos e os dados de contato do cliente ficam salvos no navegador. Fontes e bibliotecas são hospedadas localmente, então o site funciona offline após o primeiro acesso.
