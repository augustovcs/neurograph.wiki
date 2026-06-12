# Pesquisa — Neurônio: Anatomia e Estado de Repouso

> Material de pesquisa em neurociência que serve de **base para modelar a tabela `neurons`**
> do NeuroGraph. Escrito em linguagem média, pensado para quem **nunca estudou biologia**:
> o objetivo é entender *o que* estamos simulando antes de codar.
>
> Escopo: o **neurônio em repouso** (sem o disparo / potencial de ação, que é tema de outra issue).
>
> Origem: [Issue #8 — Neurônio: anatomia e funcionamento](https://github.com/augustovcs/neurograph/issues/8) ·
> pesquisa por **@evelyneberhardt657**.
> Fontes principais: Roberto Lent — *Cem Bilhões de Neurônios?*; Mundo Educação — *Neurônios*;
> Kandel, Schwartz, Jessell — *Princípios de Neurociências*; Suzana Herculano-Houzel.

---

## Índice

1. [O que é um neurônio](#1-o-que-é-um-neurônio)
2. [Anatomia: as partes do neurônio](#2-anatomia-as-partes-do-neurônio)
3. [Fluxo do sinal no neurônio](#3-fluxo-do-sinal-no-neurônio)
4. [Tipos de neurônios (função)](#4-tipos-de-neurônios-função)
5. [Classificação morfológica (complementar)](#5-classificação-morfológica-complementar)
6. [Estado de repouso e eletricidade da membrana](#6-estado-de-repouso-e-eletricidade-da-membrana)
7. [Dados e medidas úteis](#7-dados-e-medidas-úteis)
8. [Como isso se aplica ao NeuroGraph](#8-como-isso-se-aplica-ao-neurograph)

---

## 1. O que é um neurônio

**Definição.** Os neurônios, também chamados de **células nervosas**, são as células do sistema
nervoso relacionadas com a propagação do impulso nervoso. São consideradas as **unidades básicas**
desse sistema.

**Função.** Receber, processar e transmitir informações por meio de sinais nervosos.

**Observação.** Os neurônios possuem **vários prolongamentos** para receber sinais (dendritos) e,
em geral, **um único prolongamento** para emitir sinais (axônio).

> Fonte: Roberto Lent — *Cem Bilhões de Neurônios?*

### Gliócitos (células de apoio)

Os **gliócitos** são células do sistema nervoso que **trabalham em conjunto com os neurônios**,
auxiliando na **proteção, sustentação e manutenção** do ambiente necessário para o funcionamento
adequado deles. *(Fonte: Roberto Lent — Cem Bilhões de Neurônios?)*

---

## 2. Anatomia: as partes do neurônio

| Parte | Definição | Função | Observação |
|---|---|---|---|
| **Dendritos** | Prolongamentos do neurônio. | Receber sinais e informações vindas de outros neurônios. | São os "receptores" de entrada. |
| **Soma (corpo celular)** | Região central do neurônio, onde estão as principais organelas. | Manutenção e funcionamento do neurônio; abriga as estruturas das atividades celulares. | O diâmetro do soma varia bastante entre neurônios. |
| **Axônio** | Prolongamento neuronal, geralmente único, que emite os sinais produzidos. | Conduzir os sinais de saída do neurônio para outras células. | Axônio + dendritos = *neuritos*, que dão ao neurônio sua **polaridade** (entrada × saída). |
| **Terminais axônicos / Sinapse** | A sinapse é a especialização que marca a **região de contato** entre dois neurônios (ou neurônio e célula muscular). | Permitir a passagem da informação de uma célula para outra. | Os terminais axônicos participam da formação das sinapses. |
| **Bainha de mielina** | Fita espiralada disposta em torno de alguns axônios (periféricos e centrais). | Isolar o axônio e **aumentar a velocidade** de condução do impulso. | Nem todo axônio é mielinizado. |

> Fonte: Roberto Lent — *Cem Bilhões de Neurônios?*

---

## 3. Fluxo do sinal no neurônio

```
Dendritos          Soma            Axônio              Terminais         Sinapse
(recebem o    →    (processa  →    (conduz o saída  →  axônicos      →   (contato com
 sinal)            o sinal)        — isolado e         (liberam o        o próximo
                                   acelerado pela      sinal)            neurônio)
                                   bainha de mielina)
```

Em uma frase: **entra pelos dendritos → é processado no soma → sai pelo axônio → é entregue nos
terminais → cruza a sinapse até o próximo neurônio.**

---

## 4. Tipos de neurônios (função)

| Tipo | Definição | Função |
|---|---|---|
| **Sensoriais** | Recebem estímulos do próprio organismo ou do meio ambiente. | Levar informações sensoriais para serem processadas pelo sistema nervoso. |
| **Motores** | Conduzem impulsos para órgãos efetores (músculos e glândulas). | Transmitir sinais do sistema nervoso para músculos e glândulas, gerando respostas e ações. |
| **Interneurônios** | Garantem a conexão entre outros neurônios. | Conectar neurônios e permitir a comunicação entre partes diferentes do sistema nervoso. |

> Fonte: Mundo Educação — *Neurônios*.

---

## 5. Classificação morfológica (complementar)

Classificação pela **forma / número de prolongamentos** — informação complementar, útil para fases futuras.

| Tipo | Característica | Onde aparece |
|---|---|---|
| **Multipolares** | Mais de dois prolongamentos. **Tipo mais comum.** | Maioria dos neurônios. |
| **Bipolares** | Um axônio e um dendrito. | Mucosa olfatória, retina, gânglios coclear e vestibular. |
| **Pseudounipolares** | Um único prolongamento que se divide em dois ramos. | Gânglios espinais. |

> Fonte: Mundo Educação — *Neurônios*.

---

## 6. Estado de repouso e eletricidade da membrana

O foco desta pesquisa: o neurônio **em silêncio**, antes de disparar.

### Estado de repouso
Condição em que o neurônio está **em silêncio** — sem produzir sinais elétricos de informação.
Mesmo assim, **existe uma diferença de potencial elétrico constante** entre o interior e o exterior
da célula. *(Fonte: Roberto Lent.)*

### Potencial de repouso
A **diferença de potencial elétrico constante** entre as duas faces da membrana de um neurônio em repouso.
- **Valor típico: entre −60 mV e −70 mV.**
- Ou seja: mesmo sem produzir sinais, o neurônio mantém uma diferença de carga entre o interior e o meio externo. *(Fonte: Roberto Lent.)*

### Voltagem da membrana
A diferença de potencial elétrico entre o **interior** e o **exterior** da membrana.
Em repouso, o **interior do neurônio é negativo** em relação ao meio externo. *(Fonte: Roberto Lent.)*

### Bomba de sódio-potássio (Na⁺/K⁺)
Proteína da membrana responsável pelo **transporte ativo de íons**, mantendo as concentrações
corretas de sódio e potássio dentro e fora do neurônio.
- **Como funciona:** transporta **3 íons de sódio (Na⁺) para fora** e **2 íons de potássio (K⁺) para dentro**.
- Esse transporte ocorre **contra o gradiente** eletroquímico e **consome energia (ATP)**. *(Fonte: Roberto Lent.)*

### Energia e metabolismo
Mesmo em repouso, o neurônio **gasta energia** para se manter funcionando.
- A energia é usada principalmente para a **bomba de sódio-potássio** e para manter as diferenças de concentração iônica.
- A bomba pode consumir **~20% a 40%** da energia usada pelo cérebro.
- **No projeto:** a energia pode ser modelada como um **recurso consumido continuamente** pelos neurônios para permanecerem funcionais. *(Fonte: Roberto Lent.)*

---

## 7. Dados e medidas úteis

| Medida | Valor | Unidade | Fonte |
|---|---|---|---|
| Potencial de repouso | −60 a −70 | mV (milivolts) | Roberto Lent — *Cem Bilhões de Neurônios?* |
| Neurônios no cérebro humano | ~86 bilhões | unidades | Suzana Herculano-Houzel |
| Conexões (sinapses) por neurônio | milhares (≈10 mil em média; de poucas em granulares a ~100 mil em células de Purkinje) | sinapses | Kandel, Schwartz, Jessell — *Princípios de Neurociências*; Projetando Neurociência |

---

## 8. Como isso se aplica ao NeuroGraph

### 8.1 Atributos de um neurônio na simulação
- **id** — identificador único do neurônio.
- **posição** (x, y ou x, y, z) — localização espacial; útil para visualização e cálculo de vizinhança/conexões.
- **status** (vivo/morto, ativo/inativo) — se o neurônio está funcional.
- **potencial de membrana** (voltagem atual, em mV) — estado elétrico no momento; análogo ao potencial de repouso.
- **limiar de disparo** (threshold, em mV) — valor que, se atingido, dispara o impulso *(detalhado na próxima issue)*.
- **energia** — recurso interno consumido para manter o neurônio funcional; análogo ao ATP usado pela bomba Na⁺/K⁺.
- **conexões/sinapses** — lista de outros neurônios conectados (idealmente em tabela separada `synapses`).
- **tipo** (sensorial, motor, interneurônio) — opcional.

### 8.2 Fase 1 (primitiva) × fases posteriores

**Fase 1 — essencial:**
- `id`
- `posição` (mesmo simplificada, 2D)
- `status` (vivo/morto ou ativo/inativo)
- `potencial de membrana` (valor inicial fixo, ex.: **−65 mV**)
- `energia` (número simples que decai com o tempo)

**Para depois:**
- limiar de disparo e lógica de potencial de ação (próxima issue);
- tipos de neurônio (sensorial / motor / interneurônio);
- bainha de mielina / velocidade de condução;
- classificação morfológica (multipolar, bipolar, pseudounipolar).

### 8.3 Representação de "energia" (analogia: bateria carregada)
- **Valor numérico** (ex.: 0 a 100, ou "unidades de ATP").
- **O que gasta:** manter o potencial de repouso (custo passivo, contínuo); disparar um impulso (custo ativo, próxima issue); manter conexões ativas (opcional).
- **O que recarrega:** regeneração com o tempo (metabolismo simulado) ou evento externo na simulação.
- Se a energia chegar a **zero**, o `status` pode mudar para **"morto"/inativo**.

### 8.4 Sugestão de atributos para a tabela `neurons`

Proposta consolidada a partir da seção 8.1/8.2 (atributos da **Fase 1** em destaque; demais para fases futuras).
A tabela original também foi anexada como imagem na [issue #8](https://github.com/augustovcs/neurograph/issues/8).

| Campo | Tipo sugerido | Fase | Descrição |
|---|---|---|---|
| `id` | identificador único | **1** | Identifica o neurônio. |
| `position_x`, `position_y` (`position_z` depois) | número | **1** | Localização espacial para visualização/vizinhança. |
| `status` | enum (`ativo`/`inativo` ou `vivo`/`morto`) | **1** | Se o neurônio está funcional. |
| `membrane_potential` | número (mV) | **1** | Estado elétrico atual; valor inicial ex.: −65 mV. |
| `energy` | número (ex.: 0–100) | **1** | Recurso que decai com o tempo; zero → inativo. |
| `firing_threshold` | número (mV) | depois | Limiar de disparo (potencial de ação). |
| `type` | enum (sensorial/motor/interneurônio) | depois | Tipo funcional do neurônio. |
| `connections` | relação → tabela `synapses` | depois | Conexões com outros neurônios. |

---

> Esta página é material de pesquisa aprovado na issue #8. Ao implementar a tabela `neurons`,
> use a **seção 8** como referência direta; os tópicos marcados como "próxima issue" (disparo /
> potencial de ação) serão documentados em página própria.
