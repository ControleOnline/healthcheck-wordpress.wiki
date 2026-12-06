# Fluxo de release

1. `task-N` a partir de `master` → PR para `dev`.
2. `rc/X.Y.Z-rc.N` a partir de `master` com `.release/rc-manifest.json` congelado → PR para `master`.
3. Tag anotada `vX.Y.Z` só depois do merge. O workflow `release-zip` confere que a tag bate com o
   cabeçalho `Version:` do plugin e publica `healthcheck-controleonline.zip` na Release.
4. Na task, atualize juntos o `Version:` do cabeçalho, a constante `COHC_VERSION` e o `Stable tag` do
   `readme.txt` (o CI barra cabeçalho e constante diferentes).
