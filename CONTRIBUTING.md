# 🤝 Guia de Contribuição

> **Projeto: Aldeia da Baixa do Carvoeiro (131)**
> Laboratório de Arqueologia e Geociências — LAG/UNIVASF

Obrigado pelo interesse em contribuir com este projeto de Arqueologia Digital e Ciência de Dados Abertos! Este documento orienta as formas de colaboração, padrões de código e fluxo de trabalho esperados.

---

## 📌 Tipos de Contribuição Bem-vindas

Aceitamos contribuições nas seguintes categorias:

- 🐛 **Correções de dados** — erros de transcrição no dataset CSV
- 📊 **Novas análises** — notebooks com abordagens complementares (ex.: análise de rede, modelagem espacial)
- 📝 **Documentação** — melhorias no README, dicionário de dados ou metodologia
- 🗺️ **Dados espaciais** — arquivos vetoriais (shapefiles, GeoJSON) associados ao sítio
- 🔬 **Reprodutibilidade** — testes de replicação das análises em outros ambientes

---

## 🚀 Fluxo de Trabalho (Git Flow Simplificado)

### 1. Faça um fork do repositório

Clique em **Fork** no topo da página do GitHub para criar uma cópia em sua conta.

### 2. Clone o seu fork localmente

```bash
git clone https://github.com/SEU_USUARIO/baixa-carvoeiro-131.git
cd baixa-carvoeiro-131
```

### 3. Crie uma branch descritiva para a sua contribuição

```bash
# Padrões de nomenclatura:
git checkout -b fix/correcao-quantidade-decapagem3
git checkout -b feat/analise-componentes-principais
git checkout -b docs/atualiza-dicionario-dados
```

| Prefixo | Uso |
|---|---|
| `fix/` | Correção de dado ou bug |
| `feat/` | Nova funcionalidade ou análise |
| `docs/` | Melhoria de documentação |
| `data/` | Adição ou atualização de dados |

### 4. Configure e ative o ambiente

```bash
conda env create -f environment.yml
conda activate carvoeiro_env
```

### 5. Faça suas alterações e commit

```bash
git add .
git commit -m "fix: corrige contagem de raspadores na Decapagem 3 (Setor 1)"
```

**Padrão de mensagens de commit (Conventional Commits):**

```
tipo: descrição curta em português (máx. 72 caracteres)

[corpo opcional explicando o contexto arqueológico ou técnico]
```

### 6. Abra um Pull Request

Envie sua branch para o fork e abra um **Pull Request** para a branch `main` do repositório original. Descreva claramente:

- O que foi alterado
- Por quê a alteração é necessária
- Como verificar/testar a mudança

---

## 📐 Padrões para Dados (`dados_brutos_carvoeiro.csv`)

Qualquer alteração no dataset deve seguir rigorosamente:

- **Codificação:** UTF-8 com BOM (`UTF-8-sig`)
- **Separador:** vírgula (`,`)
- **Valores nulos:** célula vazia (não usar `NA`, `null` ou `0` para ausência)
- **Valores numéricos:** ponto decimal (`.`), não vírgula
- **Colunas:** não adicionar, renomear ou remover colunas sem abrir uma *Issue* primeiro
- **Categorias:** novos valores categóricos devem ser documentados no `dicionario_dados.md`

Exemplo de linha válida:

```
Cerâmica acordelada,Setor 1,Decapagem 1,8.0,Corrugada,47
```

---

## 📓 Padrões para Notebooks Jupyter

- Nomear arquivos com prefixo numérico: `03_nome_da_analise.ipynb`
- Incluir célula de cabeçalho com autoria, data e descrição
- Garantir que o notebook rode do início ao fim sem erros (`Kernel > Restart & Run All`)
- Gráficos devem ser salvos em `figuras/` com nome descritivo (ex.: `kde_espessura_dec1.png`)
- Usar resolução mínima de **300 DPI** para figuras destinadas à publicação

**Cabeçalho padrão de notebook:**

```python
# ============================================================
# Projeto: Aldeia da Baixa do Carvoeiro (131) — LAG/UNIVASF
# Notebook: [número] — [título]
# Autor(es): [Nome(s)]
# Data: [AAAA-MM-DD]
# Ambiente: carvoeiro_env (Python 3.9+)
# Descrição: [breve descrição da análise]
# ============================================================
```

---

## 🐛 Reportar Problemas (Issues)

Para reportar erros de dados, bugs ou sugerir melhorias, abra uma **Issue** no GitHub com:

1. **Título claro** (ex.: "Erro na contagem de lascas corticais — Trincheira C")
2. **Descrição do problema** com referência à publicação original quando possível
3. **Comportamento esperado vs. observado**
4. **Sugestão de correção** (opcional)

Use as etiquetas disponíveis:

| Label | Uso |
|---|---|
| `dados` | Erro ou inconsistência no CSV |
| `notebook` | Problema em script ou análise |
| `documentação` | Melhoria de texto ou dicionário |
| `discussão` | Debate sobre interpretação arqueológica |
| `duplicado` | Issue já existente |

---

## 🏛️ Diretrizes Éticas e de Atribuição

Este projeto lida com **patrimônio arqueológico e memória indígena**. Ao contribuir, você se compromete a:

- Respeitar a **integridade do registro arqueológico original**
- Citar adequadamente **Guidon, Maranca & Kestering (2007)** como fonte primária dos dados
- Não publicar ou redistribuir os dados sem manter a atribuição ao LAG/UNIVASF
- Tratar com respeito a **memória oral e a etnohistória** das comunidades associadas ao sítio

---

## 📄 Licença das Contribuições

Ao submeter uma contribuição, você concorda que ela será licenciada sob **CC BY 4.0**, a mesma licença do repositório.

---

## 💬 Contato

Dúvidas sobre o projeto? Abra uma Issue ou entre em contato com o LAG/UNIVASF pelo repositório oficial.

---

*Agradecemos sua contribuição para a preservação e democratização do patrimônio arqueológico da Serra da Capivara!* 🏔️
