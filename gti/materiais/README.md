# GTI — Slides das aulas (página dos alunos)

Os PDFs em `pdfs/aulaNN.pdf` foram montados a partir dos PPTX exportados do
NotebookLM (pasta `6-GTI/Aulas/NotebookLM` no OneDrive). Cada slide do
NotebookLM é uma imagem; o script converteu cada uma em JPEG de 1600 px e
gerou um PDF por aula. As capas em `capas/` são o primeiro slide de cada aula. Aulas 11–13 convertidas em 15/12/2026 (sharp + pdf-lib + jszip, sem ampliar os 1344 px originais, JPEG qualidade 75; capa WebP 640 × 360).
`manifesto.json` registra o arquivo original, o número de slides e o tamanho.

Para acrescentar uma aula: exportar o PPTX para a mesma pasta, repetir a
conversão e regenerar `index.html` (e o total em `../index.html`); a aula
passa a mostrar o PDF no lugar de "Slides em preparação".

O visual segue os materiais de SD: `styles.css` e `script.js` são cópias de
`sd/materiais/`, com uma regra extra (`.pending-note`) no fim do CSS.

O workflow `.github/workflows/deploy-pages.yml` publica somente
`gti/index.html` e esta pasta (sem este README). Planos, prompts, fontes e capas do
YouTube de `gti/` ficam fora do site.
