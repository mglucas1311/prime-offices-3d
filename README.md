[README.md](https://github.com/user-attachments/files/35890577/README.md)
# Prime Offices — Maquete 3D e Tour Virtual (Salas Finais 1 a 4)

Visualizador 3D interativo das salas comerciais finais 1 a 4 do pavimento tipo (2º ao 4º) do Prime Offices, em São José dos Campos – SP.

**Estudo de apresentação. Não é projeto executivo.** A geometria foi reconstruída a partir da planta POF-ARQ-PE-FL.13-R08 e precisa ser validada contra a planta oficial antes de qualquer uso comercial.

## Recursos
- Maquete 3D com rotação 360°, zoom e vistas isométrica, topo, frontal e lateral
- Controle de altura das paredes
- Tour em primeira pessoa (WASD + mouse no desktop; joystick e toque no celular) com colisão
- Seleção de ambientes
- Botão **SALAS VAZIAS / COM MÓVEIS**: mostra as salas sem mobiliário (exceto WCs)

## Como usar
Arquivo único, sem build. Abra `index.html` num navegador moderno ou publique via GitHub Pages. Requer internet (Three.js r128 via jsDelivr).

## Planta baixa 2D
`docs/planta-baixa.svg`: SVG em camadas (paredes, esquadrias, portas, mobiliário, cotas, textos), editável no Figma. Cotas com asterisco (*) são derivadas, não transcritas da planta original.

## Limitações conhecidas
- Larguras no eixo longitudinal estimadas; hall truncado em 18 m.
- Mobiliário e acabamentos são proposta de interiores, não constam da planta.
- Planta original, não a configuração atual com divisórias.
- Soma das áreas totais (193,53 m²) difere dos ~204 m² anunciados.
- Renderização procedural (não fotorrealista).

## Tecnologias
HTML, JavaScript, Three.js 0.128 (OrbitControls).
