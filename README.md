# Controle Financeiro Pessoal

Aplicativo web simples (HTML, CSS e JavaScript puro) para controle financeiro mensal, com banco de dados local em JSON. Não precisa de servidor nem instalação — basta abrir o `index.html` no navegador.

## Recursos

- Lançamento de **receitas e despesas** (descrição, valor, data e categoria)
- **Resumo mensal**: receitas, despesas e saldo do mês
- **Navegação por mês** com setas (‹ ›) e seletor de data
- **Editar** e **excluir** lançamentos
- **Metas / orçamento** por categoria, com barra de progresso e alerta de limite excedido
- **Filtros** por descrição, categoria e faixa de valor
- **Duplicar mês**: copia todos os lançamentos de um mês para o seguinte
- **Ocultar valores** (modo privacidade) com botão de olho 👁
- **Exportar / Importar** os dados em arquivo `.json` (backup)

## Como usar

1. Abra o arquivo `index.html` no navegador (duplo-clique).
2. Os dados são salvos automaticamente no `localStorage` do navegador.
3. Use **Exportar JSON** para gerar um backup e **Importar JSON** para restaurar.

## Armazenamento

Os dados ficam no `localStorage` do navegador. O arquivo `.json` exportado serve como backup e para transferir os dados entre navegadores ou computadores.

## Tecnologias

- HTML5, CSS3 e JavaScript (sem dependências externas)
