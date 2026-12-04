# Marca — Jardim das Ervas (logos originais)

Arquivos-fonte oficiais da identidade visual (alta resolução), enviados pelo Marcello.

- `logo-empilhado-original.png` — logo **empilhada** (ícone em cima, "Jardim das Ervas" + tagline embaixo). 4961×3508.
- `logo-horizontal-original.png` — logo **horizontal** (ícone + nome lado a lado). 4961×1120.

Derivado em uso no PDV:
- `../logo-icone.png` — só o **ícone** (broto), recortado da logo empilhada em alta com fundo transparente. Aparece no header do PDV Balança (layout horizontal: ícone + "Jardim das Ervas" em Montserrat).
- `logo-etiqueta-pote-empilhada.png` — logo **empilhada** recortada e reduzida (900 px de largura), usada nas etiquetas para potes (Word, `etiquetas-potes-regras.ts`), no modelo enviado pelo Marcello.

Para regerar o ícone a partir da logo empilhada, ver o passo de detecção/recorte usado (System.Drawing): detecta o quadrado verde acima do texto, recorta com folga e remove o branco externo por flood-fill → PNG transparente.
