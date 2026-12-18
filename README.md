# Ilha dos Cristais

Mini jogo 3D de exploração em mundo aberto, feito para rodar diretamente no navegador e publicado como site estático.

## Como jogar

- Use `WASD` ou as setas para andar.
- Arraste a tela ou o mouse para girar a câmera.
- No celular, use o joystick virtual.
- Encontre os 12 cristais espalhados pela ilha.

O mundo é gerado com geometria procedural: árvores, casas, rochas, lago, ponte, cristais e um ciclo visual de dia e entardecer.

## Rodar localmente

```bash
python3 -m http.server 4173
```

Depois, abra `http://localhost:4173`.

## Publicação

O jogo é um site estático em Three.js via CDN e está preparado para GitHub Pages na branch `gh-pages`.
