# Aula 02 - Comandos Básicos

## pwd

Mostra o diretório atual.

```bash
pwd
```

---

## ls

Lista arquivos e diretórios.

```bash
ls
```

Mais detalhes:

```bash
ls -la
```

---

## cd

Navegação entre diretórios.

```bash
cd pasta
```

Voltar:

```bash
cd ..
```

Home:

```bash
cd ~
```

---

## mkdir

Cria diretórios.

```bash
mkdir projeto
```

Estrutura completa:

```bash
mkdir -p src/controllers
```

---

## touch

Cria arquivos vazios.

```bash
touch app.js
```

---

## cp

Copia arquivos.

```bash
cp origem.txt destino.txt
```

---

## mv

Move ou renomeia arquivos.

```bash
mv app.js server.js
```

---

## rm

Remove arquivos.

```bash
rm arquivo.txt
```

Remover diretórios:

```bash
rm -r pasta
```

⚠️ Atenção:

```bash
rm -rf
```

Pode apagar arquivos permanentemente.

---

## cat

Mostra conteúdo de arquivos.

```bash
cat arquivo.txt
```

---

## less

Leitura de arquivos grandes.

```bash
less arquivo.log
```

---

## tail

Visualizar últimas linhas.

```bash
tail arquivo.log
```

Tempo real:

```bash
tail -f arquivo.log
```

---

## Exercício Prático

```bash
mkdir backend

cd backend

mkdir src config logs

touch server.js

touch config/app.json

touch logs/app.log

echo "API iniciada" > logs/app.log

cat logs/app.log

tail logs/app.log
```

## Aprendizado

- Navegação
- Criação de estruturas
- Manipulação de arquivos
- Leitura de logs