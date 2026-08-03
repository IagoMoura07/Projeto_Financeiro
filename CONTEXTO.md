# Contexto Geral do Projeto — Controle Financeiro Pessoal

> Documento de contexto técnico. Descreve o que o projeto é, como está organizado,
> como os dados são estruturados e quais são os pontos de atenção para futuras alterações.

## 1. Visão geral

Aplicativo web de **controle financeiro mensal** (receitas e despesas), com foco em uso pessoal.

- **Sem build, sem servidor, sem dependências externas.** É um único arquivo `index.html` que contém HTML, CSS e JavaScript. Basta abrir no navegador (duplo-clique).
- **Idioma:** pt-BR (interface, formatação de moeda `BRL` e datas `dd/mm/aaaa`).
- **Persistência:** `localStorage` do navegador, com exportação/importação em `.json` como backup.
- **Repositório:** https://github.com/IagoMoura07/Projeto_Financeiro — branch `main`, histórico com 1 commit (`1c97ec8 Projeto de controle Financeiro`).
- **Cópia local:** `C:\Users\Iago Moura\Desktop\Controle mensal`

## 2. Estrutura de arquivos

| Arquivo | Papel |
| --- | --- |
| `index.html` | **Toda a aplicação** — markup, estilos (`<style>`) e lógica (`<script>`). ~456 linhas. |
| `README.md` | Descrição para o usuário final: recursos, como usar, armazenamento. |
| `PUBLICAR-NO-GITHUB.md` | Passo a passo de publicação no GitHub (documento histórico — o repo já está publicado). |
| `.gitignore` | Ignora backups exportados (`controle-financeiro-*.json`), arquivos de SO e de editores. |
| `CONTEXTO.md` | Este documento. |

Não há `package.json`, testes, linter ou pipeline de CI. O ciclo de trabalho é: editar `index.html` → recarregar o navegador.

## 3. Modelo de dados

Tudo vive em uma única chave do `localStorage`:

- **Chave:** `controle_financeiro_db`
- **Chave auxiliar:** `cf_ocultar` (`"1"` / `"0"`) — guarda o modo privacidade.

```json
{
  "transacoes": [
    {
      "id": 1735689600000,
      "tipo": "receita",
      "descricao": "Salário",
      "valor": 4500.00,
      "data": "2026-08-05",
      "categoria": "Salário"
    }
  ],
  "metas": {
    "Alimentação": 1200.00
  }
}
```

**Campos de `transacoes[]`:**

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | number | `Date.now()` no momento da criação. Usado para editar/excluir. |
| `tipo` | `"receita"` \| `"despesa"` | Define o sinal (+/−) e a cor na tabela. |
| `descricao` | string | Texto livre; escapado no render (`escapeHtml`). |
| `valor` | number | Sempre positivo — o sinal vem de `tipo`. |
| `data` | string | Formato ISO `"YYYY-MM-DD"`. O filtro de mês usa `startsWith("YYYY-MM")`. |
| `categoria` | string | Vem da constante `CATEGORIAS`. |

**`metas`** é um mapa `categoria → limite mensal (number)`. Aplica-se **apenas a despesas** e é **global** (não é por mês): o mesmo limite é comparado com o gasto do mês exibido.

**Categorias** são fixas no código (`CATEGORIAS`, [index.html:159](index.html#L159)):
- Receita: Salário, Freelance, Investimentos, Vendas, Outros
- Despesa: Moradia, Alimentação, Transporte, Saúde, Lazer, Educação, Contas, Compras, Outros

## 4. Funcionalidades

| Funcionalidade | Onde está |
| --- | --- |
| Novo lançamento / edição (mesmo formulário) | [index.html:201](index.html#L201), [index.html:233](index.html#L233) |
| Exclusão com `confirm()` | [index.html:260](index.html#L260) |
| Resumo do mês (receitas, despesas, saldo) | [index.html:298](index.html#L298) |
| Navegação de mês (‹ › e `<input type="month">`) | [index.html:426](index.html#L426) |
| Filtros: descrição, categoria, valor mín./máx. | [index.html:284](index.html#L284) |
| Metas por categoria com barra de progresso | [index.html:267](index.html#L267), render em [index.html:326](index.html#L326) |
| Duplicar mês (copia lançamentos para o mês seguinte) | [index.html:364](index.html#L364) |
| Ocultar valores (modo privacidade 👁 / 🙈) | [index.html:435](index.html#L435) |
| Exportar / Importar JSON | [index.html:393](index.html#L393) |

## 5. Arquitetura do código

O JavaScript é procedural, sem framework, organizado em blocos comentados dentro de `<script>`:

```
Banco de dados local  → DB_KEY, CATEGORIAS, loadDB(), saveDB(), db
Estado                → tipoAtual, valoresOcultos, editId, fmt(), $()
Categorias            → preencherCategorias(), preencherFiltroCategorias()
Handlers              → submit do formulário, editar, excluir, metas
Render                → txDoMes(), aplicarFiltros(), render()
Utilitários           → escapeHtml(), hoje(), deslocarData(), rotuloMes()
Recursos              → duplicar mês, export/import, filtros, navegação, olho
Init                  → define mês/data atuais e chama render()
```

**Padrão central:** toda mutação segue `altera db → saveDB() → render()`. `render()` é a única função que escreve na tela — ela recalcula os cards, a tabela e as metas do zero a cada chamada.

**Convenções:**
- `$(id)` é atalho para `document.getElementById`.
- Nomes de variáveis e comentários em português.
- Tabela e metas são renderizadas via template string + `innerHTML`.
- Ações por linha usam `onclick="editar(id)"` inline — por isso `editar`, `excluir` e `removerMeta` precisam continuar no escopo global.

**CSS:** tema escuro definido por variáveis em `:root` (`--bg`, `--panel`, `--accent`, `--green`, `--red`, `--amber`). Layout responsivo com grid; abaixo de 820px o `.grid2` vira coluna única.

## 6. Comportamentos não óbvios (importante antes de mexer)

1. **O formulário não é limpo ao salvar.** É intencional ([index.html:220](index.html#L220)) — facilita lançar vários itens parecidos em sequência. Só o `Cancelar` faz `reset()`.
2. **Ao salvar, o mês exibido pula para o mês do lançamento** ([index.html:227](index.html#L227)), para que o item nunca "suma" por causa do filtro de mês.
3. **Editar preserva o `id` original**; a transação é substituída na mesma posição do array.
4. **`deslocarData()` ajusta o dia para o último dia do mês de destino** (31/01 → 28/02). É usada tanto por "Duplicar mês" quanto pela navegação ‹ ›.
5. **Duplicar mês soma, não substitui** — se já houver lançamentos no destino, o usuário é avisado, mas os novos são acrescentados.
6. **As metas ignoram os filtros da lista**: a barra de progresso sempre considera o mês inteiro.
7. **Importar JSON sobrescreve o banco inteiro** (`transacoes` e `metas`), sem merge e sem confirmação.
8. **Modo privacidade afeta só a exibição** — `fmt()` devolve `"R$ ••••"`, os dados continuam intactos.

## 7. Limitações conhecidas

- Dados presos ao navegador/perfil: trocar de navegador ou limpar dados do site **apaga tudo**. O `.json` exportado é o único backup.
- Sem recorrência automática, anexos, múltiplas contas/carteiras, gráficos ou relatório anual.
- Metas são globais, não por mês; não há meta para receitas.
- Categorias só mudam editando a constante no código.
- `id` baseado em `Date.now()` pode colidir em criações no mesmo milissegundo (o "duplicar mês" contorna isso somando o índice).
- Importação valida apenas a presença de `transacoes`; não valida os campos de cada item.

## 8. Ideias naturais de evolução

- Gráficos (pizza por categoria, linha de saldo mensal) — cabe sem dependências usando SVG/Canvas.
- Lançamentos recorrentes (fixos mensais) em vez do "duplicar mês" manual.
- Metas por mês e metas de receita.
- Categorias editáveis pelo usuário, salvas no próprio `db`.
- Exportar CSV para planilha.
- Confirmação/merge na importação de JSON.
- PWA (manifest + service worker) para instalar no celular e funcionar offline.

## 9. Fluxo de trabalho com Git

O clone local já está configurado com `origin` apontando para o repositório do GitHub.

```bash
git add .
git commit -m "descrição da mudança"
git push
```

O Git está instalado em `C:\Program Files\Git\cmd\git.exe`.
