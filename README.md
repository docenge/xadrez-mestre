# Xadrez do Zero ao Super Mestre

Jogo de xadrez educativo com 100 licoes, do absoluto zero ao nivel de super mestre.

## Plataformas suportadas

### Web (qualquer navegador)
Abra `index.html` em qualquer navegador. Funciona offline (PWA).

### Android (APK)
1. Abra a pasta `android/` no Android Studio
2. Build > Build Bundle(s) / APK(s) > Build APK(s)
3. O APK estara em `android/app/build/outputs/apk/debug/`

Ou use PWA Builder: https://www.pwabuilder.com
- Insira a URL do jogo hospedado
- Gere o APK automaticamente

### iOS / macOS
1. Instale Capacitor: `npm install @capacitor/core @capacitor/cli @capacitor/ios`
2. `npx cap add ios`
3. `npx cap open ios` (abre no Xcode)
4. Build no Xcode

Ou use Safari: Compartilhar > Adicionar a Tela de Inicio (PWA)

### Windows / macOS / Linux (Desktop)
1. Instale Node.js e Electron: `npm install`
2. Rodar: `npm start`
3. Build: `npm run build:win` (ou mac/linux)

### Publicacao em lojas
- **Google Play**: Use PWA Builder ou Android Studio para gerar AAB
- **App Store**: Use Xcode com Capacitor
- **Microsoft Store**: Use PWA Builder ou Electron
- **Web**: Hospede em qualquer servidor (GitHub Pages, Netlify, Vercel)

## Estrutura do projeto
- `index.html` - Jogo principal (PWA)
- `manifest.json` - Manifesto PWA
- `sw.js` - Service Worker (offline)
- `android/` - Projeto Android (WebView wrapper)
- `electron/` - App desktop
- `capacitor/` - Config Capacitor (iOS/Android nativo)
- `package.json` - Dependencias Node/Electron

## Tecnologias
- HTML5 + CSS3 + JavaScript (vanilla)
- PWA (Progressive Web App)
- Android WebView wrapper
- Electron (desktop)
- Capacitor (native mobile)
