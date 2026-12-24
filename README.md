# Projeto LaTeX — Teoria de Linguagens

Ambiente LaTeX baseado no template da Sociedade Brasileira de Computação (SBC) com scripts em Node.js para automação de compilação (`latexmk`) e limpeza de artefatos temporários.

Artigo configurado em `content/sbc-template.tex`: **Da Teoria dos Autômatos à Prática: Análise de Frequência e Mascaramento de Palavrões em Músicas com Expressões Regulares** (Área de Informática — IFMG, Campus Sabará).

---

## Estrutura do Projeto

```text
tex-teoria-de-linguagens/
├── .vscode/
│   └── settings.json             # Desativa auto-build da extensão LaTeX Workshop
├── assets/
│   ├── original-sbc-template.pdf # Referência original do template SBC
│   ├── parts-for-add.zip
│   └── sbc-zip.zip
├── content/                      # Fonte LaTeX do artigo
│   ├── sbc-template.tex          # Arquivo principal (preâmbulo e \input das seções)
│   ├── sbc-template.sty          # Estilo oficial da SBC
│   ├── sbc-template.bib          # Referências bibliográficas (BibTeX)
│   ├── sbc.bst                   # Estilo bibliográfico da SBC
│   ├── parts/                    # Seções modulares (abstract, preview, introduction, lib-review, methodology, development, conclusion)
│   ├── codes/                    # Trechos de código incluídos via listings (example-java.tex, example-py.tex)
│   └── output-dist/              # Saída da compilação (sbc-template.pdf e arquivos auxiliares)
├── scripts/
│   ├── compile.js                # Compila arquivos .tex de content/ via latexmk
│   └── clean.js                  # Remove temporários/PDFs e arquivos não referenciados na raiz de content/
├── package.json                  # Atalhos NPM (compile, clean, build)
└── README.md
```

---

## Requisitos e Instalação do Ambiente

1. **Node.js e npm**: executam os scripts em `scripts/`.
2. **Perl**: exigido pelo `latexmk`. No Windows, instale o [Strawberry Perl](https://strawberryperl.com/).
3. **Distribuição LaTeX**: **MiKTeX** (Windows) ou **TeX Live** (Linux/macOS).
4. **Pacote `latexmk`**: automatiza as passagens de compilação do `pdflatex` e do `bibtex`.

### Windows (MiKTeX)

1. Instale o [MiKTeX](https://miktex.org/download).
2. Abra o **MiKTeX Console**, acesse **Updates** e execute **Check for updates**.
3. Instale e atualize o `latexmk`:

```bash
mpm --set-repository=$(mpm --pick-repository-url)
miktex packages install latexmk
miktex packages update
```

### Linux (Debian/Ubuntu)

```bash
sudo apt install texlive-full latexmk
```

---

## Comandos Disponíveis (`package.json`)

| Comando | Script executado | Comportamento |
| :--- | :--- | :--- |
| `npm run clean` | `node scripts/clean.js` | Remove arquivos temporários e PDFs gerados em `content/` (incluindo `content/output-dist/`), além de excluir arquivos avulsos na raiz de `content/` que não sejam referenciados pelos `.tex` principais. |
| `npm run compile` | `npm run clean && node scripts/compile.js` | Executa a limpeza prévia e compila todos os arquivos `.tex` localizados diretamente em `content/`, gerando o PDF e os auxiliares em `content/output-dist/`. |
| `npm run build` | `npm run clean && npm run compile` | Executa limpeza prévia e dispara a compilação completa do projeto. |

### Notas de Uso

- **Logs detalhados de compilação**: em [`scripts/compile.js`](scripts/compile.js), altere `SHOW_SYSTEM_LOGS` de `false` para `true` para exibir a saída completa do `latexmk`/`pdflatex` no terminal.
- **Cuidado com `npm run clean`**: o script [`scripts/clean.js`](scripts/clean.js) analisa os arquivos `.tex` da raiz de `content/` (`\includegraphics`, `\bibliography`, `\bibliographystyle`, `\usepackage`, `\input` e `\include`) e remove arquivos soltos na raiz de `content/` que não estejam referenciados, além de apagar recursivamente extensões temporárias e `.pdf` não referenciados. Mantenha arquivos de apoio fora da raiz de `content/` ou em subpastas apropriadas.
- **Múltiplos `.tex` em `content/`**: qualquer novo arquivo `.tex` colocado diretamente na raiz de `content/` será detectado e compilado separadamente pelo `scripts/compile.js`.

---

## Solução de Problemas (Troubleshooting)

### 1. Erro `! I can't write on file sbc-template.pdf`
Ocorre quando o PDF em `content/output-dist/` está aberto e bloqueado por um visualizador. Feche o leitor de PDF e rode `npm run compile`.

### 2. Conflito com a extensão LaTeX Workshop no VS Code
O arquivo [`.vscode/settings.json`](.vscode/settings.json) define `"latex-workshop.latex.autoBuild.run": "never"` e `"editor.formatOnSave": false` para evitar compilações paralelas automáticas e manter o controle nos scripts NPM.

### 3. Acentuação UTF-8 em blocos do pacote `listings`
O pacote `listings` falha com caracteres multibyte (`á`, `é`, `ç`, `ã` etc.) sem mapeamento explícito. Em [`content/sbc-template.tex`](content/sbc-template.tex), o bloco `\lstset` já inclui o mapa `literate` para caracteres acentuados do português.

### 4. Arquivos incluídos com `\input{}`
Os arquivos dentro de `content/parts/` e `content/codes/` não devem conter `\documentclass`, `\usepackage` nem `\begin{document}`. Todas as declarações de preâmbulo devem ficar exclusivamente em `content/sbc-template.tex`.

### 5. `latexmk` não reconhecido no PATH (Windows)
O script [`scripts/compile.js`](scripts/compile.js) adiciona automaticamente ao `PATH` do processo os diretórios padrão do MiKTeX (`AppData/Local/Programs/MiKTeX`, `Program Files\MiKTeX`) e do Strawberry Perl (`C:\Strawberry\perl\bin`, `C:\Strawberry\c\bin`).

### 6. Janela de instalação de pacotes do MiKTeX travando a compilação
Configure o MiKTeX para instalar pacotes ausentes sem abrir prompts gráficos:

```bash
initexmf --set-config-value "[MPM]AutoInstall=1"
```

### 7. Execução de scripts desabilitada no PowerShell (`npm.ps1`)
Se o PowerShell bloquear `npm.ps1` por política de execução, chame `npm.cmd` diretamente ou execute o Node:

```powershell
& "C:\Program Files\nodejs\npm.cmd" run compile
# ou
node scripts/compile.js
```

### 8. Erros com `\nextinstitute`, `\instnum` e `\author{}` no template SBC
- Mantenha `\nextinstitute` sempre dentro do bloco `\address{...}`.
- Ao usar marcações personalizadas nas afiliações (`\inst{*}`, `\inst{**}`), mantenha `\renewcommand{\instnum}{}` após `\address{...}` para suprimir a numeração automática `1`.
- Para quebrar linhas em listas longas de autores dentro de `\author{}`, utilize `\\` (nunca `\n` literal).

### 9. Erro `File not found` em `\input{}`
Verifique se o caminho informado em `\input{...}` corresponde exatamente ao nome do arquivo em disco (por exemplo, `parts/introduction` ou `codes/example-py.tex`).
