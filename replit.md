# ShqipEagle - YouTube Subscriber Tracker PRO

## Overview
Një aplikacion web premium me një faqe që ndjek subscriber count të kanalit YouTube ShqipEagle (@xShqipEagle) me animacione profesionale, efekte vizuale të mahnitshme, dhe thënie motivuese nga David Goggins dhe hustle culture.

## Veçoritë Kryesore
- **Professional Icons**: Ikona profesionale nga Font Awesome për një pamje elegante
- **Subscriber Counter me Animacione**: Shfaq numrin aktual të subscribers me animacione të bukura (handles increases dhe decreases)
- **Advanced Particle System**: 150 grimca me ngjyra të ndryshme që lëvizin dhe lidhen me vija
- **Enhanced Confetti Effects**: 150 copa konfeti me forma dhe ngjyra të ndryshme kur rritet subscriber count
- **David Goggins Quotes**: 20 thënie motivuese nga David Goggins që rrotullohen çdo 25 sekonda
- **Hustle Culture Quotes**: 20 thënie për hustle dhe sukses që rrotullohen çdo 30 sekonda
- **Albanian Motivational Messages**: 25+ mesazhe frymëzuese në Shqip që rrotullohen çdo 20 sekonda
- **Progress Bar**: Tregon progresin drejt milestone-it tjetër me animacione të avancuara
- **Milestone Badges**: 5 badge që shkëlqejnë kur arrihen (100, 500, 1K, 5K, 10K)
- **YouTube Subscribe Button**: Buton i animuar që lidhet direkt me kanalin
- **4 Statistical Cards**: Subscribers, Videos, Total Views, dhe Average Views per video
- **Triple Glow Effects**: 3 orb me shkëlqim që lëvizin në background
- **Dark Theme Premium**: Design i errët modern me gradiente të arit dhe të kuqe
- **Responsive Design**: Funksionon përfekt në të gjitha pajisjet (desktop, tablet, mobile)
- **Real-time Updates**: Përditëson të dhënat çdo 10 sekonda
- **Logo Animuar**: Logo profesionale me ikonë shqiponje nga Font Awesome me animacione 3D

## Teknologjitë e Përdorura
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **API**: YouTube Data API v3 (with forHandle parameter)
- **Icons**: Font Awesome 6.4.0
- **Fonts**: Google Fonts (Orbitron, Poppins, Bebas Neue)
- **Animacione**: CSS3 Animations, Canvas API, Web Animations API

## Struktura e Projektit
```
.
├── server.js              # Express server që menaxhon API calls
├── package.json           # Dependencies dhe scripts
├── public/
│   └── index.html        # Faqja kryesore me të gjitha animacionet
└── replit.md             # Dokumentacioni i projektit
```

## Si Funksionon
1. Server-i Express shërben faqen statike HTML
2. JavaScript në frontend thërret `/api/channel-stats` çdo 10 sekonda
3. Server-i thërret YouTube Data API për të marrë statistikat e kanalit
4. Të dhënat shfaqen me animacione të bukura
5. Kur subscribers rritet, aktivizohen efekte speciale (konfeti, mesazhe motivuese)

## Animacionet dhe Efektet
- **Animated Background**: Sfond me gradiente që ndryshon ngjyrë vazhdimisht (5 ngjyra)
- **Advanced Particle System**: 150 grimca me ngjyra të ndryshme që lëvizin dhe lidhen me vija
- **Floating Logo**: Logo që "noton" në ajër me rotacion të lehtë
- **Pulse Effects**: Efekte të rrahjes së zemrës për logo dhe tekst
- **Shine Effects**: Efekt shkëlqimi që kalon mbi logo vazhdimisht
- **Counter Animation**: Numrat animohen kur ndryshojnë (up dhe down)
- **Hover Effects**: Kartat e statistikave ngrihen dhe shkëlqejnë kur kaloni maus
- **Enhanced Confetti Burst**: 150 copa konfeti me forma dhe ngjyra të ndryshme
- **Triple Glow Orbs**: 3 orb me shkëlqim që lëvizin në background
- **Progress Bar**: Brez progresi me efekt shkëlqimi dhe animacione gradiente
- **Text Gradients**: Tekst me ngjyra gradiente që lëvizin (red, gold, pink)
- **Badge Animations**: Badge që pulse dhe shkëlqejnë kur arrihen
- **Quote Fade Effects**: Thëniet fade in/out kur ndryshojnë
- **Bounce Animations**: Ikonat bounce vazhdimisht
- **Slide In Effects**: Mesazhe që slide in nga ana

## Konfigurime Opsionale

### YouTube API Key
Për të përdorur të dhëna reale nga YouTube:
1. Krijoni një API key në [Google Cloud Console](https://console.cloud.google.com)
2. Aktivizoni YouTube Data API v3
3. Shtoni API key në Secrets si `YOUTUBE_API_KEY`

Nëse nuk vendosni API key, aplikacioni do të përdorë të dhëna demo.

## Milestones
Aplikacioni ndjek këto milestone:
- 100 subscribers
- 500 subscribers
- 1,000 subscribers
- 5,000 subscribers
- 10,000 subscribers
- 50,000 subscribers
- 100,000 subscribers

## Thënie dhe Mesazhe Motivuese

### David Goggins Quotes (20 thënie)
Thënie të fuqishme nga David Goggins që rrotullohen çdo 25 sekonda:
- "Suffering is the true test of life"
- "Don't stop when you're tired. Stop when you're done"
- "Motivation is crap. Motivation comes and goes. When you're driven, whatever is in front of you will get destroyed"
- "Be uncommon amongst uncommon people"
- Dhe 16 thënie të tjera...

### Hustle Culture Quotes (20 thënie)
Thënie për sukses dhe hustle që rrotullohen çdo 30 sekonda:
- "Success isn't overnight. Keep grinding"
- "While they sleep, you work. While they party, you grind"
- "Your comfort zone will kill your dreams"
- "Hustle until your haters ask if you're hiring"
- Dhe 16 thënie të tjera...

### Mesazhe Motivuese në Shqip (25+ mesazhe)
Mesazhe frymëzuese në gjuhën shqipe që rrotullohen çdo 20 sekonda:
- Çdo 15 sekonda ndryshon mesazhi
- Kur subscribers rritet, shfaqet mesazh i ri
- Mesazhet janë në Shqip dhe frymëzuese

## Recent Changes

### 03 Nov 2025 - Version 2.0 (Major Upgrade)
- **✅ Added Font Awesome Icons**: Ikona profesionale për të gjitha elementet
- **✅ David Goggins Quotes**: 20 thënie motivuese nga David Goggins
- **✅ Hustle Culture Quotes**: 20 thënie për sukses dhe hustle
- **✅ Enhanced Animations**: Më shumë animacione dhe efekte vizuale
- **✅ YouTube Subscribe Button**: Buton i animuar që lidhet me kanalin
- **✅ Average Views Stat**: Statistikë e re për average views per video
- **✅ Milestone Badges**: 5 badge që shkëlqejnë kur arrihen milestones
- **✅ Triple Glow Effects**: 3 orb me shkëlqim në background
- **✅ 150 Particles**: Më shumë grimca me ngjyra të ndryshme
- **✅ Enhanced Confetti**: 150 copa konfeti me forma të ndryshme
- **✅ Better Typography**: Font Bebas Neue për titull
- **✅ Gold Accents**: Ngjyra të arit në gradiente
- **🐛 Fixed Bug**: Rregullimi i bug-ut ku subscriber count nuk përditësohej kur zvogëlohej
- **🐛 Fixed Bug**: Rregullimi i badge-ve që nuk hiqeshin kur subscribers zvogëlohej

### 03 Nov 2025 - Version 1.0 (Initial Release)
  - Setup i serverit Express me YouTube API integration
  - Krijimi i faqes HTML me animacione bazë
  - Implementimi i particle system
  - Shtimi i confetti effects
  - Krijimi i sistemit të mesazheve motivuese
  - Design responsive për të gjitha pajisjet
  - Progress bar dhe milestone tracking

## User Preferences
- Gjuha: Shqip
- Tema: E errët (dark)
- Stili: Modern, me shumë animacione dhe efekte vizuale

## E Ardhme (Mundësi për Përmirësim)
- Integrimi me OpenAI për mesazhe motivuese më kreative
- Grafikë për historikun e subscriber growth
- Ruajtja e milestone-eve në database
- Share në social media kur arrihen milestone
- Live stream status indicator
- Latest video showcase
