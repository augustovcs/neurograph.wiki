# Hub — Sistema de Movimento da Câmera

> Documentação técnica de **como a navegação em "voo livre" do Hub funciona**, do zero
> (o que é a cena 3D) até o código que de fato move a câmera. Público-alvo: quem está
> começando com React Three Fiber / Three.js no projeto.
>
> Código de referência: `Web/src/features/hub/scene/NeuralScene.tsx` (componente `FreeFlyControls`).

---

## 1. Visão geral

No Hub, o usuário "voa" por um espaço 3D usando o teclado (**WASD**) e a mira do mouse
(**segurar o botão esquerdo** e mover). Isso **não** é uma biblioteca mágica de controles —
é um componente nosso, o `FreeFlyControls`, que a cada quadro empurra a câmera de acordo
com as teclas pressionadas e gira a câmera conforme o movimento do mouse.

A regra mental mais importante:

> **A câmera é um objeto único e compartilhado. Quem desenha a cena (o renderer) usa
> esse mesmo objeto. Logo, se você alterar a posição/rotação dele, o próximo quadro já
> aparece diferente.** Mover a câmera = mexer nesse objeto.

---

## 2. As 3 peças fundamentais

Antes do movimento em si, três conceitos do React Three Fiber (r3f):

### 2.1 O `<Canvas>` cria a cena e a câmera
```tsx
<Canvas camera={{ position: [0, 2, 22], fov: 50 }}>
  <World />            {/* os neurônios, axônios, etc. */}
  <FreeFlyControls />  {/* nosso controle de voo */}
</Canvas>
```
O `<Canvas>` cria **uma** câmera (`PerspectiveCamera`) e um **loop de renderização** que
redesenha a cena ~60 vezes por segundo.

### 2.2 `useThree` — pegar a câmera "de verdade"
```ts
const camera = useThree((s) => s.camera); // a MESMA instância que o renderer usa
const gl = useThree((s) => s.gl);         // o renderer (e seu <canvas> no DOM)
```
`useThree` devolve referências ao estado interno do r3f. O `camera` aqui **não é uma
cópia** — é o objeto real. Mexer nele afeta o que aparece na tela.

### 2.3 `useFrame` — rodar código a cada quadro
```ts
useFrame((state, delta) => {
  // roda ANTES de cada desenho; 'delta' = segundos desde o último quadro
});
```
É aqui que o movimento contínuo (andar com WASD) acontece: a cada quadro lemos as teclas
pressionadas e deslocamos a câmera um pouquinho.

---

## 3. Sistema de coordenadas e os eixos da câmera

Three.js usa um sistema destro:
- **X** → direita
- **Y** → cima
- **Z** → **para trás**; portanto **−Z é "para frente"** (a câmera "olha" na direção −Z).

Para mover **relativo à direção que a câmera está olhando**, usamos os métodos
`translate*`, que andam ao longo dos **eixos locais** da câmera (já considerando a rotação
atual):

| Método | Move a câmera… |
|---|---|
| `camera.translateZ(-d)` | para frente |
| `camera.translateZ(d)` | para trás |
| `camera.translateX(d)` | para a direita (strafe) |
| `camera.translateX(-d)` | para a esquerda |
| `camera.translateY(d)` | para cima |
| `camera.translateY(-d)` | para baixo |

> Por isso "andar para frente" continua certo mesmo depois de você girar a câmera: o
> `translateZ` respeita a orientação atual.

---

## 4. Rotação: Euler + Quaternion (a mira)

A câmera guarda a orientação como um **quaternion** (`camera.quaternion`) — ótimo para o
motor, ruim para a gente raciocionar. Para a mira, é mais natural pensar em dois ângulos:
- **yaw** (virar para os lados) → eixo **Y**
- **pitch** (olhar para cima/baixo) → eixo **X**

Usamos um `THREE.Euler` com **ordem `"YXZ"`** para representar isso:
```ts
const euler = useRef(new THREE.Euler(0, 0, 0, "YXZ"));
```
**Por que `"YXZ"`?** A ordem define quais eixos giram primeiro. Com `YXZ`, aplicamos
primeiro o yaw (Y) e depois o pitch (X). É a ordem clássica de câmera em primeira pessoa —
evita o efeito de "tombar" (roll indesejado) quando você combina virar + olhar pra cima.

No movimento do mouse, ajustamos esses ângulos e **convertemos de volta** para quaternion:
```ts
euler.current.y -= dx * sensitivity; // yaw
euler.current.x -= dy * sensitivity; // pitch
camera.quaternion.setFromEuler(euler.current);
```

Travamos o pitch para a câmera **não capotar**:
```ts
const lim = Math.PI / 2 - 0.01;      // ~89,4°
euler.current.x = Math.max(-lim, Math.min(lim, euler.current.x));
```

---

## 5. Mira **direta** (sem suavização) — a diferença para o `FlyControls`

Este foi um ponto importante do design. O `FlyControls` do drei faz uma mira baseada em
**velocidade**: quanto mais longe você arrasta o cursor do ponto inicial, mais rápido a
câmera gira, e ela continua girando enquanto o cursor estiver deslocado. Isso dá uma
sensação "flutuante/suave".

Nós queríamos resposta **seca, 1:1**. Então usamos o **delta** do mouse (o quanto ele se
moveu *desde o último evento*) e aplicamos direto na rotação, sem easing nem inércia:
```ts
const dx = e.clientX - last.current.x; // quanto o mouse andou desde o último evento
const dy = e.clientY - last.current.y;
last.current = { x: e.clientX, y: e.clientY };
euler.current.y -= dx * sensitivity;   // aplicação imediata
euler.current.x -= dy * sensitivity;
```
Resultado: a câmera gira exatamente o que o mouse andou e **para na hora** que o mouse
para.

---

## 6. O componente completo, comentado

```tsx
function FreeFlyControls({ speed = 9, sensitivity = 0.0024 }) {
  const camera = useThree((s) => s.camera);
  const gl = useThree((s) => s.gl);

  // Estado mantido em refs (não causa re-render do React):
  const keys = useRef<Set<string>>(new Set()); // teclas pressionadas agora
  const dragging = useRef(false);              // botão esquerdo está segurando?
  const last = useRef({ x: 0, y: 0 });         // última posição do mouse
  const euler = useRef(new THREE.Euler(0, 0, 0, "YXZ")); // yaw/pitch acumulados

  // (A) Liga/desliga os ouvintes de teclado e mouse uma única vez:
  useEffect(() => {
    const el = gl.domElement;
    euler.current.setFromQuaternion(camera.quaternion); // começa da orientação atual

    const onKeyDown = (e) => keys.current.add(e.code);
    const onKeyUp   = (e) => keys.current.delete(e.code);

    const onDown = (e) => {                 // começou a segurar o botão esquerdo
      if (e.button !== 0) return;
      dragging.current = true;
      last.current = { x: e.clientX, y: e.clientY };
      el.setPointerCapture(e.pointerId);    // continua recebendo o mouse mesmo fora do canvas
      el.style.cursor = "grabbing";
    };
    const onMove = (e) => {                  // olhar (apenas enquanto arrasta)
      if (!dragging.current) return;
      const dx = e.clientX - last.current.x;
      const dy = e.clientY - last.current.y;
      last.current = { x: e.clientX, y: e.clientY };
      euler.current.y -= dx * sensitivity;  // mira direta, sem suavização
      euler.current.x -= dy * sensitivity;
      const lim = Math.PI / 2 - 0.01;
      euler.current.x = Math.max(-lim, Math.min(lim, euler.current.x));
      camera.quaternion.setFromEuler(euler.current);
    };
    const onUp = (e) => {                    // soltou o botão
      dragging.current = false;
      el.style.cursor = "";
      try { el.releasePointerCapture(e.pointerId); } catch {}
    };

    window.addEventListener("keydown", onKeyDown);
    window.addEventListener("keyup", onKeyUp);
    el.addEventListener("pointerdown", onDown);
    el.addEventListener("pointermove", onMove);
    window.addEventListener("pointerup", onUp);
    return () => { /* remove todos os listeners ao desmontar */ };
  }, [camera, gl, sensitivity]);

  // (B) A cada quadro, move a câmera conforme as teclas:
  useFrame((_, delta) => {
    const k = keys.current;
    const boost = k.has("ShiftLeft") || k.has("ShiftRight") ? 2.6 : 1; // Shift acelera
    const d = Math.min(delta, 0.05) * speed * boost; // 'delta' deixa o movimento
                                                     // independente do FPS
    if (k.has("KeyW")) camera.translateZ(-d);
    if (k.has("KeyS")) camera.translateZ(d);
    if (k.has("KeyA")) camera.translateX(-d);
    if (k.has("KeyD")) camera.translateX(d);
    if (k.has("KeyR") || k.has("Space")) camera.translateY(d);
    if (k.has("KeyF")) camera.translateY(-d);
  });

  return null; // não desenha nada — é puro "comportamento"
}
```

### Por que `return null`?
O componente não renderiza geometria nenhuma. Ele existe só para **rodar lógica** (ouvir
eventos e empurrar a câmera). É um padrão comum em r3f: componentes "de comportamento" que
retornam `null`.

### Por que `useRef` em vez de `useState`?
`useState` dispararia re-render do React a cada tecla/movimento — caríssimo a 60 FPS.
Com `useRef` guardamos o estado mutável sem re-renderizar; quem "lê" esse estado é o
`useFrame`, que já roda todo quadro.

---

## 7. Detalhes que importam

- **`delta` (independência de FPS):** multiplicar a velocidade por `delta` (segundos por
  quadro) faz a câmera andar a mesma distância por segundo, rode a 30 ou 144 FPS.
- **`Math.min(delta, 0.05)`:** se a aba perde o foco e volta, `delta` pode vir gigante e a
  câmera "teleportaria". O clamp limita esse salto.
- **`e.code` (não `e.key`):** usamos `KeyW`, `KeyA`… (posição física da tecla), então
  funciona igual em teclado QWERTY/AZERTY e ignora maiúsculas/acentos.
- **`setPointerCapture`:** garante que, ao arrastar, o canvas continue recebendo o mouse
  mesmo que o cursor saia da área dele — a mira não "trava" no meio do giro.
- **Botão esquerdo apenas:** `if (e.button !== 0) return;` — botão direito/meio não miram.

---

## 8. Controles (resumo para o usuário)

| Tecla / Mouse | Ação |
|---|---|
| **W / S** | frente / trás |
| **A / D** | esquerda / direita (strafe) |
| **R / F** (ou **Espaço** / F) | subir / descer |
| **Shift** | acelerar (~2,6×) |
| **Botão esquerdo + mover o mouse** | olhar ao redor (direto) |

---

## 9. Como ajustar

No `NeuralScene.tsx`:
```tsx
<FreeFlyControls speed={9} sensitivity={0.0024} />
```
- **`speed`** — velocidade de deslocamento (unidades 3D por segundo). Maior = mais rápido.
- **`sensitivity`** — sensibilidade da mira (radianos por pixel do mouse). Maior = gira
  mais com menos movimento.

Ideias de evolução: inverter o eixo Y do mouse (preferência), suavização opcional,
limites de área (não deixar voar para longe demais), ou um modo "pointer lock" estilo FPS.

---

## 10. Resumo em uma frase

> O Hub não usa um "controle especial": um componente React (`FreeFlyControls`) pega a
> **mesma** câmera que o renderer usa (`useThree`) e, a cada quadro (`useFrame`) e a cada
> evento de mouse, **empurra/gira esse objeto diretamente** — por isso o movimento aparece.

---

_Relacionado: este sistema vive na cena 3D do Hub (Three.js / React Three Fiber), parte do
**Módulo 1 — Main**._
