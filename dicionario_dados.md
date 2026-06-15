# 📋 Dicionário de Dados — `dados_brutos_carvoeiro.csv`

> **Sítio Aldeia da Baixa do Carvoeiro (131)**
> Laboratório de Arqueologia e Geociências — LAG/UNIVASF

---

## Informações Gerais do Dataset

| Campo | Valor |
|---|---|
| **Nome do arquivo** | `dados_brutos_carvoeiro.csv` |
| **Codificação** | UTF-8 com BOM (UTF-8-sig) |
| **Separador** | vírgula (`,`) |
| **Número de registros** | 192 |
| **Número de colunas** | 6 |
| **Fonte primária** | Guidon, Maranca & Kestering (2007) |
| **Método de extração** | Engenharia de dados híbrida (pdfplumber + codificação manual auditada) |
| **Última atualização** | Junho de 2026 |

---

## Descrição das Colunas

### 1. `Categoria`
**Tipo:** Categórica nominal (string)

Classificação macro do vestígio arqueológico. Define a grande classe tecnológica a que o artefato pertence.

| Valor | Descrição |
|---|---|
| `Cerâmica acordelada` | Fragmentos produzidos pela técnica de acordelamento (roletes sobrepostos) |
| `Cerâmica modelada` | Fragmentos produzidos por modelagem livre da argila |
| `Indústria Lítica` | Artefatos de pedra lascada ou polida |

---

### 2. `Local`
**Tipo:** Categórica nominal (string)

Unidade espacial de proveniência horizontal do vestígio dentro do sítio arqueológico. Corresponde às unidades de escavação abertas pela equipe.

| Valor | Descrição | Área (m²) | Densidade superficial |
|---|---|---|---|
| `Superfície` | Coleta de superfície geral do sítio | — | — |
| `Setor 1` | Expansão da Trincheira A; núcleo residencial — flanco norte | ~17,15 | ~10,49 frag/m² |
| `Trincheira A` | Trincheira inicial, incorporada ao Setor 1 | incluso | incluso |
| `Trincheira B` | Centro do platô; área de circulação | ~6,00 | ~0,00 frag/m² |
| `Trincheira C` | Flanco sul; atividades periféricas | ~21,00 | ~1,04 frag/m² |

---

### 3. `Nível`
**Tipo:** Categórica ordinal (string)

Delimitação estratigráfica vertical da escavação. Os níveis estão listados do mais recente (topo) ao mais antigo (base), seguindo o princípio da superposição de Steno.

| Valor | Posição | Conteúdo dominante | Período aproximado |
|---|---|---|---|
| `Superfície Atual` | Topo | Cerâmica mista | Histórico / Contemporâneo |
| `Camada Superfície` | Superior | Cerâmica Corrugada + Sem Decoração | Pré-colonial tardio |
| `Decapagem 1` | Superior | Pico cerâmico — domínio Corrugado | Pré-colonial |
| `Decapagem 2` | Médio | Cerâmica estruturada + modelada + roletes | Pré-colonial |
| `Decapagem 3` | **Ruptura** | Colapso cerâmico + eclosão lítica | **Limite de transição** |
| `Decapagem 4` | Basal | 100% lítico | Holoceno Médio (>5.000 AP) |
| `Decapagem 5` | Basal | 100% lítico | Holoceno Médio (>5.000 AP) |

> ⚠️ **Nota estratigráfica:** A Decapagem 3 representa a **interface multicomponente** do sítio — o limite entre a ocupação ceramista pré-colonial e a ocupação basal de caçadores-coletores pré-cerâmicos.

---

### 4. `Metrica_Dimensao_mm`
**Tipo:** Quantitativa contínua (float) *ou* Categórica (string para líticos)

Para **cerâmicas:** armazena a espessura da parede do fragmento em **milímetros (mm)**.
Para **líticos:** armazena a descrição da matéria-prima ou tipo de suporte (e.g., `quartzo`, `quartzito`, `sílex`).

| Contexto | Tipo | Exemplo de valores |
|---|---|---|
| Cerâmica | Numérico (mm) | `4.0`, `6.0`, `8.0`, `10.0`, `13.0` |
| Lítico | String | `"quartzo"`, `"quartzito"`, `"sílex"` |

---

### 5. `Tipo_Artefato`
**Tipo:** Categórica nominal (string)

Variável que descreve a técnica decorativa (cerâmicas) ou a tipologia formal (líticos).

**Cerâmicas:**

| Valor | Descrição técnica |
|---|---|
| `Corrugada` | Superfície externa com corrugamento — roletes sobrepostos visíveis, não alisados. Paredes espessas (8–13 mm). Função: armazenamento e cocção |
| `Sem decoração` | Superfície lisa, sem tratamento decorativo externo. Paredes finas (4–8 mm). Função: serviço e consumo |
| `Roletes aparentes` | Técnica de construção visível na superfície. Variante intermediária |

**Líticos:**

| Valor | Descrição técnica |
|---|---|
| `Bloco de rocha` | Núcleo não trabalhado ou matéria-prima bruta |
| `Estilha` | Resíduo de talhe; microlasca sem morfologia intencional |
| `Lasca com córtex` | Lasca cortical — evidência de debitagem inicial do núcleo |
| `Lasca sem córtex` | Lasca interna — estágio avançado de redução |
| `Raspador` | Ferramenta retocada com gume transversal; uso em processamento de matérias orgânicas |
| `Machado` | Artefato polido; indicador de atividades silvícolas |
| `Faca` | Lasca com gume longitudinal; uso em corte |

---

### 6. `Quantidade`
**Tipo:** Quantitativa discreta (integer)

Contagem absoluta de fragmentos ou peças para a combinação específica das demais variáveis (Categoria + Local + Nível + Métrica + Tipo). Representa a frequência artefatual bruta registrada na publicação original.

| Campo | Valor |
|---|---|
| **Tipo** | Inteiro não-negativo |
| **Mínimo** | 1 |
| **Total acumulado (superfície)** | 771 fragmentos cerâmicos mapeados |

---

## Estatísticas Descritivas Gerais

| Variável | n registros | Categorias únicas |
|---|---|---|
| `Categoria` | 192 | 3 |
| `Local` | 192 | 5 |
| `Nível` | 192 | 7 |
| `Tipo_Artefato` | 192 | 10 |

---

## Notas sobre Qualidade dos Dados

- Os dados foram extraídos de um documento PDF legado com limitações técnicas de digitalização (tabelas sem linhas de grade, fragmentação de caracteres).
- A extração foi realizada via `pdfplumber` com validação manual linha a linha, seguindo protocolo de engenharia de dados híbrida.
- Registros com ambiguidade foram conservados com anotação, não descartados.
- O arquivo é exportado em **UTF-8 com BOM** para garantir compatibilidade com Excel, QGIS, R e Python.

---

## Como Citar este Dataset

> LAG/UNIVASF. **Dataset: Aldeia da Baixa do Carvoeiro (131) — Dados Arqueológicos Abertos**. GitHub: https://github.com/lag-laboratorio/baixa-carvoeiro-131, 2026. Baseado em: GUIDON, N.; MARANCA, S.; KESTERING, C. Nota Prévia sobre o Sítio Aldeia da Baixa do Carvoeiro (131). UNIVASF, 2007.
