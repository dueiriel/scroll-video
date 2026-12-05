# Teste isolado do scroll-video no layout da PLD Sys (nada publicado)

A = site atual · B = motor scroll-video (vídeo no scroll) · C = só CSS (`animation-timeline: view()`), sem vídeo.
Vídeo de teste B: gradiente animado gerado pelo ffmpeg (sem banco de imagem nem IA), 9 s, 1280x720 e 720x1280.
Medido a 390 px (iframe), servidor local, sem limitação de rede.

| | A | B | C |
|---|---|---|---|
| Peso inicial (KB) | 0 recursos externos | 25,8 (motor 17 + css 0,7 + capa 8) | 0 |
| Vídeo, ao chegar na seção | — | 207 KB (celular 720x1280) | — |
| Altura da página (390) | 3516 px | 5856 px (+3 telas) | 3516 px |
| Estouro horizontal | não | não | não |
| Vídeo acompanha o scroll | — | sim (0 s → 5,5 s nos 10 passos) | — |
