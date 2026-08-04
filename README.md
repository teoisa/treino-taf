# Treino TAF — CFSd BM 2027

App pessoal (PWA) para acompanhar o plano de treino físico do TAF/TCF do concurso
CFSd BM 2027 (Corpo de Bombeiros Militar de Minas Gerais).

- **Tela Hoje / Semana / Evolução / Ajustes**
- Registro de desempenho com **conversão para a pontuação oficial** (tabela feminina)
- Teste de 2.400m semanal com **pace calculado automaticamente**
- **Nota final estimada** do TCF e gráficos de evolução
- Funciona **offline** e **guarda os dados no próprio aparelho** (localStorage)

> Os dados de treino ficam apenas no navegador do dispositivo — nunca no repositório.

## Como rodar

Basta abrir o `index.html`. Para instalar como app no celular, hospede a pasta
(ex: GitHub Pages) e use "Adicionar à tela inicial".

## Arquivos

- `index.html` — o app completo (HTML + CSS + JS)
- `manifest.webmanifest` — configura ícone e modo tela cheia (PWA)
- `sw.js` — service worker (cache para uso offline)
- `icon.png` — ícone do app
