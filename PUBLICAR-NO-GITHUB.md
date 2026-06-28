# Como publicar este projeto no GitHub

> Rode os comandos no seu terminal (Git Bash, PowerShell ou Prompt) **dentro da pasta do projeto**:
> `C:\Users\Iago\Desktop\Controle mensal`

## 1. Limpar a pasta .git quebrada (importante)

Foi criada uma pasta `.git` inválida automaticamente. Apague ela primeiro.

**PowerShell:**
```powershell
Remove-Item -Recurse -Force .git
```

**Git Bash:**
```bash
rm -rf .git
```

## 2. Iniciar o repositório e fazer o primeiro commit

```bash
git init
git branch -M main
git config user.name "Iago Moura"
git config user.email "iagoperera@gmail.com"
git add .
git commit -m "Controle financeiro pessoal: app HTML/CSS/JS com banco local em JSON"
```

## 3. Criar o repositório no GitHub

### Opção A — com GitHub CLI (mais rápido)
Se tiver o `gh` instalado e logado (`gh auth login`):
```bash
gh repo create controle-mensal --public --source=. --push
```
Pronto! Já cria e envia.

### Opção B — pelo site
1. Acesse https://github.com/new
2. Nome: `controle-mensal` → **Create repository** (não marque "Add README").
3. Copie a URL do repositório (ex.: `https://github.com/SEU-USUARIO/controle-mensal.git`) e rode:
```bash
git remote add origin https://github.com/SEU-USUARIO/controle-mensal.git
git push -u origin main
```

## Pronto!

Depois, para enviar novas alterações:
```bash
git add .
git commit -m "descrição da mudança"
git push
```

---

**Observação:** o `.gitignore` já ignora os backups exportados (`controle-financeiro-*.json`), então eles não vão para o repositório.
