ESPARTAGEEK - ARQUIVOS PWA PARA PREPARAR O APK

O que está incluído:
- index.html: site com tags PWA e registro do service worker
- manifest.webmanifest: identidade instalável do app
- sw.js: cache do app shell para uma abertura offline básica
- assets/: logo e ícones 192x192 / 512x512

Como publicar:
1. Envie o conteúdo desta pasta para a raiz do projeto EspartaGeek no Vercel.
2. Faça o deploy e teste o site em HTTPS.
3. Confirme que /manifest.webmanifest, /sw.js e /assets/icon-512.png abrem no navegador.
4. Instale o site pelo Chrome para testar a experiência PWA.

Para gerar o APK TWA:
- Precisamos do URL público exato do site.
- Definir o applicationId Android, sugestão: app.vercel.espartageek.twa
- Gerar uma chave de assinatura própria da EspartaGeek.
- Gerar /.well-known/assetlinks.json com o SHA-256 do certificado dessa chave.
- Montar e assinar o APK/AAB via Bubblewrap/Android tooling e testar no aparelho.

IMPORTANTE:
- Não reutilizar nem compartilhar a keystore privada do Flores Music.
- O painel Admin com senha dentro do index.html não é segurança real; para uma loja publicada, admin e dados de produtos devem migrar para autenticação/backend.
- O service worker dá cache básico da página e ícones. Carrinho, produtos e perfil atuais usam armazenamento local do navegador, não sincronizam entre dispositivos.
