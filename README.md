# Financias MB

App pessoal de finanças para iPhone, publicado em https://mcbehnck.github.io/financias/

- Um arquivo só (`index.html`, HTML + CSS + JS puro, sem build), hospedado no GitHub Pages.
- Dados ficam no próprio aparelho (`localStorage`). Não há servidor.
- Instalar: abrir no Safari > Compartilhar > Adicionar à Tela de Início.
- `sw.js` guarda a página para abrir sem internet.

## Funções (versão 1)

- Lançamento rápido de gasto ou receita (botão +)
- Categorias editáveis com ícone e cor
- Resumo do mês (entrou, saiu, saldo) com navegação entre meses
- Lista de lançamentos com busca e filtros (tipo, categoria, período)
- Orçamento mensal por categoria, com aviso aos 80% e ao estourar
- Gráfico de gastos por categoria
- Backup: exportar e importar JSON
- Atalho: `?novo=1` no endereço abre direto a tela de novo lançamento

## Formato do backup

```json
{ "app": "financias", "exportedAt": "...", "data": { "v": 1, "cats": [...], "txs": [...], "settings": {...} } }
```

Valores ficam em centavos (`amount: 1250` = R$ 12,50).
