# Fábrica da lista do dia · Tipo de Viajante V3 (China)

Publica `https://odanielqueiroz.github.io/<este-repositorio>/sugestoes_v3.json` (GitHub Pages, pasta `docs/`).

- Roda todo dia às 6h30 e 8h30 de Brasília (`.github/workflows/diario.yml`), depois da fábrica da V2 (5h).
- Baixa a lista da V2 (`lieluenzo.github.io/lielu-valores-tipo-viajante/sugestoes_v2.json`).
- Lê no site da Lielu as saídas da China com dia marcado e preço (`site_lielu.py`, leitor do C-3PO).
- Iniciante: igual à V2, sem nenhuma alteração. Intermediário e Experiente: China nos cartões 1 e 2 (regra no topo de `gerar_v3.py`).
- Conferência antes de gravar: formato igual ao da página, Iniciante idêntico ao da V2, China só com saídas do site de hoje, sem preço.
  Se falhar, o passo sai com erro, nada é gravado e a lista de ontem continua no ar.

Teste local: `python3 -I gerar_v3.py --saida /tmp/teste.json`
