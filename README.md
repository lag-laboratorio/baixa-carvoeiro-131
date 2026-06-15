# 🪨 Aldeia da Baixa do Carvoeiro (131) — Repositório de Dados Abertos

> **Laboratório de Arqueologia e Geociências — LAG/UNIVASF**
> Parque Nacional Serra da Capivara · Piauí · Brasil

[![Licença](https://img.shields.io/badge/licença-CC%20BY%204.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.9%2B-green.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/status-ativo-brightgreen.svg)]()
[![DOI](https://img.shields.io/badge/DOI-em%20processo-orange.svg)]()

---

## 📖 Sobre o Projeto

Este repositório disponibiliza publicamente os **dados arqueológicos abertos (Open Data)**, os **scripts de análise computacional** e a **documentação metodológica** produzidos no âmbito do estudo de reanálise do sítio arqueológico multicomponente **Aldeia da Baixa do Carvoeiro (Sítio 131)**, localizado no Parque Nacional Serra da Capivara, São Raimundo Nonato, Piauí.

O trabalho se baseia na mineração e estruturação dos dados contidos na Nota Prévia histórica publicada por **Guidon, Maranca e Kestering (2007)**, disponível no repositório institucional da UNIVASF, e aplica técnicas de **Ciência de Dados** (Python/Pandas/Seaborn) para reinterpretar estatisticamente o registro arqueológico do sítio.

### Contexto Histórico

A Aldeia da Baixa do Carvoeiro está situada no topo da chapada da **Serra Branca**, a 492 m de altitude, a aproximadamente **600 metros do Olho D'água da Serra Branca** — fonte perene que funcionou como polo biocultural de atração ao longo de milênios. A tradição oral regional preservou o registro do abandono abrupto da aldeia no século XIX, durante conflito com o Coronel Vitorino. As escavações arqueológicas revelaram que esta ocupação histórica foi apenas o último capítulo de uma sequência multicomponente que recua ao **Holoceno Médio (> 5.000 AP)**.

---

## 🔬 O que este Repositório Contém

| Componente | Descrição |
|---|---|
| `dados/dados_brutos_carvoeiro.csv` | Dataset principal com 192 registros analíticos (cerâmica + lítico) |
| `notebooks/01_mineracao_dados.ipynb` | Pipeline de mineração e engenharia de atributos |
| `notebooks/02_analise_estatistica.ipynb` | KDE, seriação estratigráfica e visualizações |
| `docs/` | Documentação metodológica e dicionário de dados |
| `figuras/` | Saídas gráficas geradas pelos notebooks |

---

## 🧱 Sítio Arqueológico: Síntese

| Atributo | Valor |
|---|---|
| **Código do sítio** | 131 |
| **Nome** | Aldeia da Baixa do Carvoeiro |
| **Localização** | Serra Branca, PNSC — Piauí, Brasil |
| **Altitude** | ~492 m |
| **Área escavada** | ~980 m² |
| **Natureza** | Sítio multicomponente (céu aberto) |
| **Componente basal** | Caçadores-coletores pré-cerâmicos (Holoceno Médio) |
| **Componente superior** | Agricultores-ceramistas pré-coloniais |
| **Fonte primária** | Guidon, Maranca & Kestering (2007) |

---

## ⚙️ Como Reproduzir as Análises

### 1. Pré-requisitos

- [Anaconda](https://www.anaconda.com/download) ou [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
- Git

### 2. Clonar o repositório

```bash
git clone https://github.com/lag-laboratorio/baixa-carvoeiro-131.git
cd baixa-carvoeiro-131
```

### 3. Criar e ativar o ambiente virtual

```bash
conda env create -f environment.yml
conda activate carvoeiro_env
```

### 4. Iniciar o Jupyter Notebook

```bash
jupyter notebook
```

Acesse a pasta `notebooks/` e execute os notebooks na ordem numérica.

---

## 📊 Principais Resultados

### Especialização Funcional da Cerâmica (KDE)
A modelagem por Estimação de Densidade de Kernel demonstrou **segregação micrométrica** entre dois grupos tecnológicos:
- **Cerâmica Sem Decoração** → moda em **6 mm** (vasilhames de serviço/consumo)
- **Cerâmica Corrugada** → platô entre **8–10 mm** (armazenamento/cocção)

### Seriação Estratigráfica (Setor 1)
A sequência vertical evidenciou **ruptura tecnológica radical na Decapagem 3**, marcando a transição entre:
- Camadas basais (Dec. 4–5): **100% lítico** — caçadores-coletores pré-cerâmicos
- Camadas superiores (Dec. 1–2): **domínio cerâmico** — agricultores-ceramistas

### Organização Espacial Intra-sítio
| Zona | Densidade (frag./m²) | Interpretação |
|---|---|---|
| Flanco Norte (Setor 1 / Tr. A) | ~10,49 | Núcleo residencial doméstico |
| Centro (Trincheira B) | ~0,00 | Área de circulação / pátio central |
| Flanco Sul (Trincheira C) | ~1,04 | Atividades periféricas |

---

## 🗂️ Estrutura do Repositório

```
baixa-carvoeiro-131/
│
├── README.md                        ← Este arquivo
├── LICENSE                          ← CC BY 4.0
├── environment.yml                  ← Ambiente conda (carvoeiro_env)
│
├── dados/
│   ├── dados_brutos_carvoeiro.csv   ← Dataset principal (192 registros, UTF-8 BOM)
│   └── dicionario_dados.md          ← Documentação das variáveis
│
├── notebooks/
│   ├── 01_mineracao_dados.ipynb     ← Extração e engenharia de atributos
│   └── 02_analise_estatistica.ipynb ← KDE + seriação + análise espacial
│
├── figuras/
│   ├── kde_espessura_ceramica.png
│   ├── seriacao_setor1.png
│   └── planta_dispersao_dec01.png
│
└── docs/
    ├── metodologia.md
    └── referencias.md
```

---

## 📚 Referências

**Fonte primária dos dados:**

> GUIDON, Niède; MARANCA, Sílvia; KESTERING, Celito. **Nota Prévia sobre o Sítio Aldeia da Baixa do Carvoeiro (131) — Serra Branca**. Relatório Técnico de Escavação Arqueológica. Repositório Digital Institucional, Universidade Federal do Vale do São Francisco (UNIVASF), 2007.

**Artigo associado a este repositório:**

> LAG/UNIVASF. **Entre o Olho D'Água e o Refúgio de Altitude: Mineração de Dados Abertos e Análise Espacial Intra-sítio na Aldeia da Baixa do Carvoeiro, Piauí**. *(em processo de submissão — 2026)*

---

## 🤝 Como Contribuir

Contribuições são bem-vindas! Consulte o arquivo [`CONTRIBUTING.md`](CONTRIBUTING.md) para diretrizes detalhadas sobre como colaborar com este projeto.

---

## 📄 Licença

Este projeto é disponibilizado sob a licença **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Você pode usar, adaptar e redistribuir os dados e scripts, desde que cite adequadamente a fonte. Veja o arquivo [`LICENSE`](LICENSE) para detalhes.

---

## 🏛️ Instituição

**Laboratório de Arqueologia e Geociências (LAG)**
Universidade Federal do Vale do São Francisco — UNIVASF
Parque Nacional Serra da Capivara — Piauí, Brasil

---

*"A modelagem de dados arqueológicos abertos resgata a integridade de acervos documentais e estabelece uma ponte metodológica rigorosa entre a memória oral, a cultura material e o tempo profundo."*
