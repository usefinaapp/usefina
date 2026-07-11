# Fina — Suas Finanças 💗

Assistente financeira pessoal em formato PWA (Progressive Web App), 100% front-end, em português (pt-BR).

## Estrutura do projeto

```
FINA-APP/
├── assets/              # Imagens do app (logo, avatar, ícone dos termos)
│   ├── avatar-fina.png
│   ├── logo-loading.png
│   ├── logo.png
│   └── termos-icon.png
├── css/
│   └── styles.css       # Todos os estilos do app (temas, layout, componentes)
├── fonts/               # Fonte Montserrat (OTF) nos pesos 400/600/700/800/900
│   ├── Montserrat-Regular.otf
│   ├── Montserrat-SemiBold.otf
│   ├── Montserrat-Bold.otf
│   ├── Montserrat-ExtraBold.otf
│   └── Montserrat-Black.otf
├── icons/               # Ícones do PWA (instalação / favicon / iOS / Windows)
│   ├── apple-touch-icon.png  (180×180)
│   ├── favicon.png           (64×64)
│   ├── icon-192.png          (192×192)
│   ├── icon-512.png          (512×512)
│   └── mstile.png            (150×150)
├── js/
│   ├── fonts-boot.js    # Pré-carregamento das fontes
│   ├── app.js           # Núcleo do app: ícones SVG, temas, teclado, init,
│   │                    #   painel carteira e inteligência local da Fina
│   └── ui.js            # Registro do Service Worker, gestos mobile,
│                        #   central de ajuda e chat
├── index.html           # Página principal (estrutura de todas as telas/modais)
├── manifest.json        # Manifesto do PWA (nome, cores, ícones, orientação)
├── sw.js                # Service Worker — cache offline (cache-first)
└── AUDIT_SUMMARY.txt    # Resumo da separação de arquivos
```

## Como rodar

O app precisa ser servido por HTTP (o Service Worker não funciona via `file://`).

```bash
# Opção 1 — Python
python3 -m http.server 8080

# Opção 2 — Node
npx serve .
```

Depois abra `http://localhost:8080` no navegador (idealmente no celular ou no
modo responsivo do DevTools, viewport 390×844).

## Instalação como app (PWA)

- **Android/Chrome:** menu ⋮ → "Adicionar à tela inicial".
- **iOS/Safari:** botão Compartilhar → "Adicionar à Tela de Início".

Depois de instalado, o app abre em tela cheia e funciona offline (cache
gerenciado pelo `sw.js`).

## Tecnologias

- HTML5 + CSS3 + JavaScript puro (sem frameworks e sem dependências externas)
- PWA: `manifest.json` + Service Worker com cache offline
- Ícones SVG inline (tabela `ICON_PATHS` em `js/app.js`)
- Dados persistidos em `localStorage` — nada sai do dispositivo
