# Guia Casa da Azóia

Guia local interativo para os hóspedes da Casa da Azóia (Azóia, Sintra). Projeto de marca Huse Innovation.

- Site: https://guia.casadaazoia.pt (GitHub Pages)
- `index.html` — a app inteira
- `data/conditions.json` — previsão de mar e vento, atualizada todos os dias
- `img/` — fotografias (créditos dentro da app e em `credits.json`)
- Fonte The Future: não incluída no repositório até confirmar a licença de uso web.
- `tv/` — ecrã de boas-vindas para a smart TV da sala (https://guia.casadaazoia.pt/tv/): Wi-Fi com QR, hoje na aldeia, mar e marés, sugestões em rotação e QR para abrir o guia no telemóvel. Com o comando: ← → muda de ecrã, OK abre o modo Explorar (categorias, fichas com fotos e QR para o Maps; Voltar fecha). Os sítios são lidos do `index.html`, por isso aparecem sozinhos. `tv/qrcode.js` = qrcode-generator 1.4.4 (MIT).
