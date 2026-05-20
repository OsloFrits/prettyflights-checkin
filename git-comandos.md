# Comandos Git

## 1. Inicialização de Repositórios

---

## git init

Inicializa um novo repositório Git local.

### Exemplo 1

```bash
git init
```

### Exemplo 2

```bash
git init projeto-checkin
```

---

## git clone

Cria uma cópia local de um repositório remoto.

### Exemplo 1

```bash
git clone https://github.com/user/repositorio.git
```

### Exemplo 2

```bash
git clone https://github.com/user/api.git meu-projeto
```

---

## 2. Verificação e Controle de Arquivos

---

## git status

Exibe o estado atual do repositório.

### Exemplo 1

```bash
git status
```

### Exemplo 2

```bash
git status -s
```

---

## git add

Adiciona arquivos para a área de stage.

### Exemplo 1

```bash
git add arquivo.txt
```

### Exemplo 2

```bash
git add .
```

---

## git restore

Restaura alterações em arquivos.

### Exemplo 1

```bash
git restore arquivo.txt
```

### Exemplo 2

```bash
git restore .
```

---

## git rm

Remove arquivos do repositório.

### Exemplo 1

```bash
git rm teste.txt
```

### Exemplo 2

```bash
git rm -r pasta/
```

---

## 3. Commits

---

## git commit

Salva alterações no histórico do projeto.

### Exemplo 1

```bash
git commit -m "feat: adiciona validação de login"
```

### Exemplo 2

```bash
git commit -am "fix: corrige erro de autenticação"
```

---

## git commit --amend

Edita o último commit realizado.

### Exemplo 1

```bash
git commit --amend -m "docs: atualiza README"
```

### Exemplo 2

```bash
git commit --amend
```

---

## 4. Branches

---

## git branch

Gerencia branches do repositório.

### Exemplo 1

```bash
git branch
```

### Exemplo 2

```bash
git branch feature/login
```

---

## git checkout

Troca de branch ou restaura arquivos.

### Exemplo 1

```bash
git checkout develop
```

### Exemplo 2

```bash
git checkout -b feature/checkin
```

---

## git switch

Alternativa moderna ao checkout para troca de branches.

### Exemplo 1

```bash
git switch main
```

### Exemplo 2

```bash
git switch -c hotfix/login-error
```

---

## git merge

Integra alterações entre branches.

### Exemplo 1

```bash
git merge develop
```

### Exemplo 2

```bash
git merge feature/checkin-validation
```

---

## git rebase

Reorganiza commits sobre outra branch.

### Exemplo 1

```bash
git rebase main
```

### Exemplo 2

```bash
git rebase develop
```

---

## 5. Histórico e Comparação

---

## git log

Exibe o histórico de commits.

### Exemplo 1

```bash
git log
```

### Exemplo 2

```bash
git log --oneline
```

---

## git diff

Mostra diferenças entre versões de arquivos.

### Exemplo 1

```bash
git diff
```

### Exemplo 2

```bash
git diff main develop
```

---

## 6. Repositórios Remotos

---

## git remote

Gerencia repositórios remotos.

### Exemplo 1

```bash
git remote -v
```

### Exemplo 2

```bash
git remote add origin https://github.com/user/projeto.git
```

---

## git push

Envia commits locais para o repositório remoto.

### Exemplo 1

```bash
git push origin main
```

### Exemplo 2

```bash
git push -u origin develop
```

---

## git pull

Atualiza o repositório local com alterações remotas.

### Exemplo 1

```bash
git pull
```

### Exemplo 2

```bash
git pull origin develop
```

---

## git fetch

Busca atualizações remotas sem fazer merge.

### Exemplo 1

```bash
git fetch
```

### Exemplo 2

```bash
git fetch origin
```

---

## 7. Controle Avançado

---

## git stash

Salva alterações temporariamente.

### Exemplo 1

```bash
git stash
```

### Exemplo 2

```bash
git stash pop
```

---

## git reset

Desfaz commits ou alterações.

### Exemplo 1

```bash
git reset --soft HEAD~1
```

### Exemplo 2

```bash
git reset --hard HEAD~1
```

---

## git tag

Cria marcações de versão no repositório.

### Exemplo 1

```bash
git tag v1.0.0
```

### Exemplo 2

```bash
git tag -a v1.0.1 -m "Hotfix"
```