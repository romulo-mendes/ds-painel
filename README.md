# ds-painel

Página do painel externo do servidor (site do GitHub Pages).

Este repositório só guarda a página já montada. O código-fonte fica no repositório do servidor, na pasta `painel/`.
Para atualizar: montar de novo com `node painel/ferramentas/montar-pagina.js --api <endereço da função> --sem-copias --saida index.html`
e fazer um commit aqui. A página não leva nenhum arquivo do servidor: tudo é lido depois do login.
