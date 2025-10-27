# 🌀 Sync Folders – Backup Local com `rsync`

Este projeto fornece um **script simples e fiável** para sincronizar ficheiros entre duas pastas locais — ideal para cópias de segurança entre discos, reorganização de dados e redundância offline.

---

## ⚙️ Instalação

1. Garante que tens o `rsync` instalado (de preferência a versão moderna via Homebrew):

   ```bash
   brew install rsync
   ```

2. Coloca o ficheiro `sync-folders.sh` num diretório acessível e dá-lhe permissão de execução:

   ```bash
   chmod +x sync-folders.sh
   ```

---

## 🚀 Utilização Básica

### 1. Simular (sem copiar ficheiros)
Antes de copiares qualquer coisa, é recomendável fazer um teste:

```bash
DRY_RUN=1 ./sync-folders.sh /source /destination
```

O script mostra o que **iria copiar/apagar**, sem alterar nada.

---

### 2. Copiar ficheiros
Executa a sincronização real (sem apagar ficheiros no destino):

```bash
./sync-folders.sh /source /destination
```

---

### 3. Espelhar (apagar ficheiros antigos no destino)
Usa com **muito cuidado** — faz com que o destino fique igual à origem, apagando o que já não existe na origem:

```bash
MIRROR=1 ./sync-folders.sh /source /destination
```

---

## 🔍 Ficheiros de Exclusão

Podes criar um ficheiro `.rsync-ignore` para definir padrões de exclusão:

```
# caches e diretórios temporários
.DS_Store
Thumbs.db
node_modules/
.git/
*.tmp
.cache/
```

E passá-lo ao script:

```bash
EXCLUDES_FILE=~/.rsync-ignore ./sync-folders.sh /source /destination
```

---

## ⏸️ Interromper e Retomar

- Podes parar o processo com **Ctrl + C** em qualquer momento.  
- O `rsync` guarda ficheiros incompletos na pasta `.rsync-partial`, e retomará automaticamente na próxima execução.

---

## 🧾 Logs e Auditoria

Cada execução cria um ficheiro de log em `~/rsync-logs/` com o nome:

```
YYYY-MM-DD_HH-MM-SS_sync.log
```

O log contém progresso, ficheiros alterados e estatísticas da transferência.

---

## 💡 Exemplos Práticos

### Backup para dois discos externos
```bash
./sync-folders.sh /source /Volumes/DiskA/Backup
./sync-folders.sh /source /Volumes/DiskB/Backup
```

### Verificação sem apagar ficheiros
```bash
DRY_RUN=1 EXCLUDES_FILE=~/.rsync-ignore ./sync-folders.sh /source /destination
```

---

## 🧠 Recomendações

- Usa **APFS**, **EXT4** ou outro sistema de ficheiros fiável nos discos.
- Evita `--compress` e `--checksum` em discos locais (tornam tudo mais lento).
- Verifica regularmente o estado dos discos (`fsck`, `diskutil verifyVolume`, etc.).
- Manténs sempre **duas cópias físicas** dos teus dados — nunca confies num único disco.

---

## 📦 Estrutura do Projeto

```
sync-folders.sh    → script principal
README.md          → este ficheiro
.rsync-ignore      → (opcional) padrões de exclusão
```

---

## 📜 Licença

MIT License © 2025 — Alexandre Andrade (groovenspoat)
