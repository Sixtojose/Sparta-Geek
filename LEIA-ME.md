# SpartaGeek PWA → APK

1. Copie para a RAIZ do seu site (pasta public/ se usar framework): `icons/`, `manifest.json`, `sw.js`, `offline.html`.
2. Mescle o `vercel.json` com o seu (se já tiver um).
3. Cole o conteúdo de `head-snippet.html` no index.html.
4. Faça deploy na Vercel (HTTPS é obrigatório).
5. Teste: Chrome > F12 > Application > Manifest (sem erros) e Lighthouse > PWA.
6. Gere o APK em https://www.pwabuilder.com : cole a URL do site > Package for stores > Android > baixe o .zip (vem com APK e AAB + keystore. GUARDE a keystore!).
   Alternativa: Bubblewrap (`npm i -g @bubblewrap/cli` → `bubblewrap init --manifest=https://SEU-SITE/manifest.json` → `bubblewrap build`).
