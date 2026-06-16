# NeuroGraph — Modelagem Computacional de Neurônios

> Base biológica: Roberto Lent (*Cem Bilhões de Neurônios?*) e Eric Kandel (*Principles of Neural Science*)
>
> Objetivo: fornecer parâmetros biologicamente plausíveis para a simulação de neurônios no NeuroGraph.

---

## Modelo Integrate-and-Fire (Integra-e-Dispara)

O modelo **Integrate-and-Fire (I&F)** é uma simplificação computacional do comportamento neuronal.

A ideia central é simples:

1. O neurônio acumula estímulos recebidos.
2. A voltagem da membrana aumenta.
3. Quando a voltagem ultrapassa um limiar, ocorre um disparo.
4. Após o disparo, a voltagem retorna ao potencial de repouso.
5. O neurônio entra em um período refratário antes de poder disparar novamente.

### Analogia

Pode ser imaginado como um capacitor:

- Entradas carregam o capacitor.
- Ao atingir um limite, ocorre uma descarga.
- O sistema retorna ao estado inicial.

### Variáveis principais

| Variável | Símbolo | Valor típico |
|-----------|---------|--------------|
| Potencial de repouso | V_rest | -65 mV |
| Limiar de disparo | V_th | -55 mV |
| Pico do potencial de ação | V_peak | +40 a +50 mV |
| Constante de tempo | τ | 10–20 ms |

### Versão simplificada

```text
V_novo = V_atual + entradas − decay

Se V_novo >= V_th:
    dispara
    V = V_rest
```

### Vantagens

- Simples de implementar.
- Baixo custo computacional.
- Escala para milhares de neurônios.
- Mantém comportamento biologicamente plausível.

### Limitações

- Não reproduz a forma exata do potencial de ação.
- Não modela canais iônicos individualmente.
- Não reproduz bursting ou adaptação de frequência.

### Observação

O modelo **Hodgkin-Huxley** é mais fiel biologicamente, mas possui custo computacional muito maior. Para o NeuroGraph, o Integrate-and-Fire é suficiente para a Fase 1.

---

## Potencial de Ação (Disparo Neural)

O potencial de ação é o evento fundamental da comunicação neural.

### Potencial de repouso

Estado basal do neurônio.

```text
≈ -60 a -70 mV
```

### Limiar (Threshold)

Valor mínimo necessário para gerar um disparo.

```text
≈ -55 mV
```

Se a despolarização não atingir esse valor, nenhum potencial de ação será produzido.

### Despolarização

Entrada rápida de íons sódio (Na⁺).

```text
≈ +40 a +50 mV
```

A voltagem sobe rapidamente e o interior do neurônio torna-se positivo em relação ao exterior.

### Repolarização

Saída de íons potássio (K⁺).

A membrana retorna aos valores próximos ao potencial de repouso.

---

## Lei do Tudo ou Nada

O potencial de ação segue a Lei do Tudo ou Nada.

- Abaixo do limiar → não ocorre disparo.
- Acima do limiar → ocorre disparo completo.

A intensidade do estímulo não altera o tamanho do potencial de ação.

O que varia é a frequência dos disparos.

---

## Frequência de Disparo (Firing Rate)

A frequência de disparo representa quantos potenciais de ação um neurônio produz por segundo.

A unidade utilizada é Hertz (Hz).

### Exemplos

| Frequência | Significado |
|------------|------------|
| 1 Hz | 1 disparo por segundo |
| 10 Hz | 10 disparos por segundo |
| 50 Hz | 50 disparos por segundo |
| 100 Hz | 100 disparos por segundo |
| 200 Hz | 200 disparos por segundo |

A intensidade da informação é geralmente codificada pela frequência dos disparos e não pela amplitude do potencial de ação.

### Valores observados na literatura

| Situação | Frequência |
|-----------|-----------|
| Atividade baixa | ~10 Hz |
| Atividade elevada | ~200 Hz |
| Estimulação tetânica | 500–1000 Hz |

---

## Somação

Antes de disparar, o neurônio integra sinais recebidos.

### Somação Temporal

Ocorre quando sinais chegam repetidamente em intervalos curtos.

```text
Entrada A
Entrada A
Entrada A
→ soma dos efeitos
→ disparo
```

Os potenciais pós-sinápticos se acumulam ao longo do tempo até atingir o limiar.

### Somação Espacial

Ocorre quando diferentes neurônios enviam sinais simultaneamente.

```text
Entrada A
Entrada B
Entrada C
→ soma dos efeitos
→ disparo
```

Os sinais são combinados espacialmente para produzir uma despolarização maior.

---

## Período Refratário

Após um disparo, o neurônio não pode disparar imediatamente novamente.

### Período Refratário Absoluto

Nenhum novo potencial de ação pode ser gerado.

```text
≈ 1–2 ms
```

### Período Refratário Relativo

É possível disparar novamente, mas exige um estímulo mais intenso.

```text
≈ 5–10 ms
```

### Importância

O período refratário:

- Limita a frequência máxima de disparo.
- Evita disparos contínuos.
- Garante a propagação unidirecional do potencial de ação.

---

## Frequência Máxima de Disparo

O período refratário impõe um limite fisiológico para a frequência máxima.

### Fórmula

```text
f_max = 1 / t_refratário
```

### Exemplos

| Período Refratário | Frequência Máxima |
|--------------------|------------------|
| 1 ms | 1000 Hz |
| 2 ms | 500 Hz |
| 5 ms | 200 Hz |
| 10 ms | 100 Hz |

Na prática, a frequência sustentada costuma ser menor devido ao período refratário relativo.

---

## Conversão de Frequência para Probabilidade por Tick

O NeuroGraph opera em ticks de simulação.

A probabilidade de disparo pode ser estimada por:

```text
P = f_Hz × (Δt_ms / 1000)
```

Onde:

- `f_Hz` = frequência de disparo
- `Δt_ms` = duração do tick em milissegundos

Essa abordagem trata os disparos como eventos probabilísticos independentes e é adequada para o MVP.

### Exemplos (tick = 10 ms)

| Frequência | Probabilidade |
|------------|--------------|
| 1 Hz | 1% |
| 5 Hz | 5% |
| 10 Hz | 10% |
| 50 Hz | 50% |
| 100 Hz | 100% |

Valores acima de 100% indicam que o tick escolhido é grande demais para representar corretamente aquela frequência.

### Recomendação de Tick

| Tick | Cobertura aproximada |
|--------|-----------|
| 1 ms | até 1000 Hz |
| 5 ms | até 200 Hz |
| 10 ms | até 100 Hz |

**Tick recomendado para o MVP:** 10 ms.

---

## Estrutura Recomendada para `biological_signals`

Campos sugeridos:

| Campo | Finalidade |
|---------|-----------|
| neuron_id | Identificação do neurônio |
| timestamp | Momento do evento |
| membrane_voltage | Voltagem observada |
| threshold_voltage | Limiar utilizado |
| firing_rate | Frequência configurada |
| refractory_until | Controle refratário |
| source_neuron | Origem do sinal |
| target_neuron | Destino do sinal |
| synapse_weight | Peso da conexão |
| signal_type | Excitatório ou inibitório |
| simulation_run_id | Identificador da simulação |

---

## Recomendação para a Fase 1

### Implementar

- Potencial de repouso
- Limiar de disparo
- Período refratário
- Somação espacial simples

### Simplificar

- Hodgkin-Huxley
- Canais iônicos
- Bursting
- Adaptação de frequência
- Atrasos sinápticos

### Arquitetura mínima viável

```text
NeuronState
  id
  voltage
  threshold
  refractoryUntil
  connections

SimulationClock
  currentTime
  tickDuration

BehaviorService.tick()
  verificar refratário
  somar entradas
  atualizar voltagem
  verificar limiar
  disparar
  propagar sinal
  registrar evento
```

### Decisão recomendada

Para a Fase 1, implementar apenas:

- Potencial de repouso
- Limiar de disparo
- Período refratário
- Somação espacial simplificada

Esses mecanismos fornecem boa plausibilidade biológica com baixa complexidade de implementação.

---

## Dados de Referência

| Grandeza | Valor |
|-----------|--------|
| Potencial de repouso | -60 a -70 mV |
| Limiar de disparo | -55 mV |
| Pico da despolarização | +40 a +50 mV |
| Duração do potencial de ação | < 1 ms |
| Período refratário absoluto | ~1–2 ms |
| Período refratário relativo | 5–10 ms |
| Frequências observadas | ~10 Hz e ~200 Hz |
| Estimulação tetânica | 500–1000 Hz |

---

## Referências

1. Lent, Roberto. *Cem Bilhões de Neurônios? Conceitos Fundamentais de Neurociência*. Editora Atheneu.
2. Kandel, Eric R.; Schwartz, James H.; Jessell, Thomas M. *Principles of Neural Science*. 5ª edição.
3. Gerstner, W.; Kistler, W. M. *Spiking Neuron Models*. Cambridge University Press, 2002.