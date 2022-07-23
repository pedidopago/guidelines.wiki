# Static generation [📕](https://nextjs.org/docs/basic-features/pages#static-generation-without-data)
Páginas estáticas trazem diversos benefícios para um site como um melhor desempenho, carregamento mais rápido, melhor SEO. Por padrão todas as páginas que não dependem de dados externos são buildadas como páginas estáticas, entretanto muitos são os casos em que é necessário termos uma página estática com dados obtidos de fontes externas. Para isso podemos utilizar ao longo do projeto as estratégias a baixo onde cada uma se encaixar melhor.

Este fluxograma pode ajudar a escolher a estratégia mais adequada para a página em questão
![image](https://user-images.githubusercontent.com/13477112/180610414-64b92c81-edd6-4eeb-aa7e-9cbaad0e939f.png)

## Static site generation (SSG) [📕](https://nextjs.org/docs/basic-features/pages#static-generation-with-data)
Quando a página precisa ser estática por questão de desempenho ou SEO, mas depende de conteúdo externo. Durante a build a função `getStaticProps` e `getStaticPaths` são executadas para buscar dados externos que serão usados para buildar a página. O cliente recebe uma página estática, mas os dados obtidos pela função `getStaticProps` só serão atualizados em uma nova build.

## Server-side rendering (SSR) [📕](https://nextjs.org/docs/basic-features/pages#server-side-rendering)
Quando a página precisa ser estática por questão de SEO, mas depende de conteúdo externo que é constantemente atualizado. A cada requisição a função `getServerSideProps` é executada para buscar dados externos, a página então é gerada com esses dados e retornada para o cliente. O cliente recebe uma página estática com os dados atualizados a cada requisição, mas essa resposta leva mais tempo já que precisa terminar de executar a função que obtém os dados externos e então montar a página.

## Incremental static regeneration (ISG) [📕](https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration)
Quando a página precisa ser estática por questão de desempenho ou SEO, depende de conteúdo externo, mas precisa ser atualizada em certas circunstâncias. Utiliza uma estratégia semelhante ao SSG, mas permite gerar a página novamente a cada determinado intervalo ou sob demanda (On demand revalidation).

### On demand revalidation [📕](https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration#on-demand-revalidation)
Em alguns casos a melhor estratégia para uma página é SSG, o conteúdo da página não muda com frequência, mas é importante que ele esteja sempre atualizado. Para esses casos o Next.js permite executar uma função que gera novamente a página.
Um exemplo em que essa estratégia se prova útil é em uma página de produto que precisa ser estática para carregar rapidamente e por questões de SEO. Os dados do produto não são alterados com frequência, mas assim que o valor do produto for alterado é de suma importância que a página seja gerada novamente, senão clientes visualizariam valores divergentes na página e no carrinho.

## Client Hydration
Quando dados externos são obtidos no cliente. Algumas páginas estáticas podem ser geradas com dados externos iniciais, mas carregar novos/outros dados uma vez que já estejam no cliente. Geralmente páginas privadas que não precisam necessariamente serem carregadas o mais rápido possível utilizam essa estratégia, como, por exemplo, a lista de pedidos realizados pelo cliente. 