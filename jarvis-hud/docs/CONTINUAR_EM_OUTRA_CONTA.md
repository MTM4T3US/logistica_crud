# JARVIS OS — tudo para continuar numa conta nova

> **Como usar:** na conta nova, abra o Claude Code (web ou app) com acesso ao repositório
> `MTM4T3US/logistica_crud`, branch `ccr-41dc01f1-0wlbjp`, e cole o bloco "PROMPT DE ABERTURA" abaixo. Este
> arquivo está no próprio repositório: o chat novo lê tudo daqui. Os relatórios de cada versão estão em `jarvis-hud/docs/`.

---

## PROMPT DE ABERTURA (cole no chat novo)

```
Você vai continuar o projeto JARVIS OS, que eu desenvolvi com o Claude em outra conta. Leia primeiro, nesta
ordem: jarvis-hud/docs/CONTINUAR_EM_OUTRA_CONTA.md (este resumo, com regras e pendências), jarvis-hud/README.md,
jarvis-hud/docs/RELATORIO_0.7.md e, quando precisar, os outros RELATORIO_*.md e FECHADURA.md.
Trabalhe no branch ccr-41dc01f1-0wlbjp, rode os testes antes de cada commit (backend: pytest; frontend:
npx tsc --noEmit e npm run build) e siga as regras da seção "Regras que não mudam". Fale comigo em português,
de forma direta. Depois de ler, me diga em poucas linhas o estado do projeto e o que está pendente.
```

---

## Quem sou e como trabalhamos

- Uso Windows 11 num notebook ASUS TUF A15: Ryzen 7 7435HS, 16 GB de RAM, RTX 2050. Moro em **Itumbiara-GO**.
- Desenvolvimento em dois chats:
  - **chat da nuvem** (este tipo de sessão): escreve o código, testa em Linux, faz commit e push e gera o zip
    `jarvis-os-X.zip` (`git archive --format=zip --prefix=jarvis-hud/ HEAD:jarvis-hud`);
  - **chat do Windows** (Claude Code no meu PC): testa de verdade com o roteiro `docs/PROMPT_TESTE_WINDOWS.md` e
    devolve um `RELATORIO_WINDOWS_X.md` + um `.patch`;
  - o chat da nuvem aplica o patch **sobre o commit de onde o zip saiu**, junta com a versão atual e resolve os
    conflitos.
- **Explicações:** prefiro respostas em português, diretas, com o que foi feito, o que foi testado e o que falta.
- **Honestidade:** nunca diga que algo funciona sem ter testado; separe "real", "dublê/simulado" e "pendente".

## O projeto (estado na versão 0.7.0, commit `db8390f`)

A pasta é `jarvis-hud/`, dentro do repositório (que também tem um CRUD de logística sem relação).

- **HUD:** React 19 + TypeScript + Vite + Three.js/React Three Fiber + Zustand (`src/`). Cena holográfica: núcleo,
  plataforma, planeta, rosto em malha e cidade 3D.
- **Núcleo:** Python/FastAPI em `127.0.0.1:8765` (`backend/app`). WebSocket com token de sessão e checagem de
  Host e Origin.
- **Gemini:** usado na conversa. Comandos conhecidos passam pelo roteador local (`app/router.py`), sem gastar
  cota.
- **App do Windows:** `JARVIS.bat` / `jarvis_app.pyw`, com bandeja, atalhos `Ctrl+Alt+J` / `Ctrl+Alt+Espaço` e
  opção de iniciar com o Windows.
- **Testes:** 368 no núcleo (`cd backend && .venv/bin/python -m pytest -q`); teste de navegador em
  `scripts/e2e.mjs` (21 verificações).

### O que existe, por versão

- **0.2–0.3:** voz (Gemini TTS ou local), microfone, palavra "Jarvis" detectada no PC, LEDs ELK-BLEDDM por
  Bluetooth, controle do Windows.
- **0.4:** entrada por rosto real (biblioteca Human, só descritores no disco, PIN reserva); música de entrada do
  próprio usuário; boas-vindas com clima (Open-Meteo) e notícias (Google Notícias); mapa real de Itumbiara
  (OpenStreetMap).
- **0.5:**
  - controle amplo do PC, com confirmação nas ações de risco;
  - computer use pelo Gemini;
  - agenda local com lembretes;
  - lâmpadas Smart Life/Tuya pela rede local;
  - fechadura própria: só trancar e ver, protocolo HMAC, módulo de firmware `firmware/fechadura_jarvis/`.
- **0.6:** app de bandeja; cenas da casa (bom dia, cinema, foco, boa noite, saindo) por voz, botão ou horário;
  HUD novo (abas nas Configurações, histórico `L`, ajuda `?`).
- **0.6.1:** cidade redesenhada (casas ilustrativas nas quadras, prédios do OSM com contorno); antisserrilhado
  SMAA; entrada só pelo rosto, sem piscar (a piscada virou opção).
- **0.7:**
  - **celular:** página na rede de casa, porta 8766, pareamento por QR;
  - **Telegram:** um bot, um chat pareado;
  - **atualizador:** `ATUALIZAR.bat`;
  - **assistente:** lista de compras, anotações, dólar e Bitcoin, notícias do time, resumo da semana;
  - **computador:** Pomodoro com a fita, "lê pra mim", modo jogo, gestos com a câmera;
  - **visual:** chuva e noite no mapa, descanso de tela, cores de humor no núcleo.

## Regras que não mudam

- **Destrancar a porta não existe**: nem por voz, nem pelo celular, nem pelo Telegram, nem por cena. A fechadura
  só tranca, entra em "modo trancado" e mostra o estado. Não acionar a abertura pelo app nem pelo painel do Render.
- **Fora do PC** (celular e Telegram) ficam bloqueados:
  - computer use;
  - digitar e atalhos de teclado;
  - captura de tela e ler a seleção;
  - Lixeira e encerrar processos.

  O nome desse bloqueio no código é `REMOTE_DENY`.
- **Comandos da IA:** nunca vêm de comando de terminal; nada de rodar comandos arbitrários.
- **Ações destrutivas:** pedem confirmação específica.
- **Microfone:** a palavra "Jarvis" é detectada no PC antes de qualquer envio; a escuta contínua só liga com
  consentimento; áudio para a nuvem só com consentimento.
- **Rede:** serviços só em `127.0.0.1` por padrão; o celular é um servidor separado, desligado por padrão; nunca
  abrir portas no roteador (fora de casa: Tailscale).
- **Segredos e dados:** nunca imprimir nem commitar `backend/.env`, chaves, tokens ou `secrets.h`. Também ficam
  fora do Git:
  - `backend/data/`, incluindo `aparelhos.json`, `telegram.json` e `fechadura.json`;
  - `backend/models/`;
  - os `devices.json` / `tinytuya.json` do Tuya.
- **LEDs:** não apresentar animação no painel como prova de que o aparelho físico respondeu; o que foi comprovado
  está em `RELATORIO_WINDOWS_0.3.md`.
- **Música:** não baixar nem distribuir música protegida; a música de entrada é arquivo do próprio usuário.
- **Commits e PRs:** não escrever identificadores de modelo de IA neles; não criar PR sem eu pedir.
- **Faturamento:** não habilitar sem autorização.

## Pendências (em ordem)

1. **Teste no Windows da 0.7** — ainda não foi enviado. O chat do Windows estava terminando um teste anterior.
   - Quando ele mandar o relatório e o `.patch`, juntar na 0.7 antes de enviar a 0.7 para ele.
   - Roteiro: `docs/PROMPT_TESTE_WINDOWS.md`, fases 17 a 25.
   - Na primeira vez, copiar à mão `ATUALIZAR.bat` e `backend/scripts/atualizar.py` para a pasta instalada.
2. **Fechadura do TCC** (adiada por mim):
   - hardware: ESP32 DevKit, solenoide 12 V, teclado, app com rosto e botão, backend no Render;
   - falta encaixar `firmware/fechadura_jarvis/JarvisLock.h` no firmware, pôr no Wi-Fi e parear com
     `backend/scripts/parear_fechadura.py`;
   - roteiro pronto para o chat do Windows: veja a seção "Roteiro da fechadura" abaixo.
3. **"Modo servidor" 24/7:** tenho um segundo computador **sem Bluetooth, câmera ou áudio**.
   - Plano combinado: ele vira a central sempre ligada (Telegram, celular, lembretes, cenas, Tuya, fechadura), e
     o PC principal conecta nele para o HUD, a voz, o rosto e o controle do Windows.
   - Com um adaptador Bluetooth USB perto da fita, ele também controla os LEDs.
   - Falta saber as configurações dele (processador, RAM, sistema).
   - A hospedagem compartilhada da Hostinger (plano Unlimited) **não serve** para o núcleo.
4. **Persiana automática caseira** (rolô de tecido com corrente de bolinhas em laço, foto enviada):
   - **pronto:** os motores Wi-Fi prontos custam acima de R$ 360, então ficou o caseiro;
   - **lista do caseiro (já comprável):**
     - ESP32 DevKit;
     - motor NEMA 17 com driver TMC2209 (ou A4988);
     - fonte 12 V 2 A, step-down LM2596, conector P4;
     - micro switch de fim de curso;
     - capacitor 100 µF 25 V;
     - suporte em L para NEMA 17;
     - jumpers, protoboard e caixinha;
   - **não comprar:** motor 28BYJ-48 (fraco), relé;
   - **falta para a polia da corrente:** o diâmetro da bolinha, a distância de 10 bolinhas, o tamanho da
     persiana, a distância da tomada e se ela é leve ao puxar;
   - **firmware:** no padrão da fechadura (`/status`, `/open`, `/close`, `/position`, assinado). O dispositivo
     "Persiana" já existe no JARVIS como simulador.
5. **Ideias aprovadas para depois:**
   - "modo férias" (luzes simulando presença; não precisa de sensor);
   - parte "Casa" quando eu comprar sensores: ar e TV por infravermelho, sensor de porta, câmera na porta,
     temperatura.

## Roteiro da fechadura (para o chat do Windows)

Está em `docs/FECHADURA.md` (ligações e protocolo) e no `PROMPT_TESTE_WINDOWS.md` (fase 16). Regras:
- fazer backup do firmware;
- mostrar o diff e pedir autorização antes de gravar o ESP32;
- a senha do Wi-Fi e o segredo do pareamento, o usuário digita no `secrets.h`;
- solenoide por relé ou MOSFET, com diodo 1N4007;
- nunca criar rota de destrancar.

## Ambiente da nuvem (dicas)

- **Rede:**
  - `api.open-meteo.com` e `overpass-api.de` foram liberados no ambiente antigo;
  - o Overpass derruba conexões vindas da nuvem, então a cidade foi desenhada sobre um mapa sintético;
  - hosts bloqueados (não insistir): onrender.com, PlatformIO, Espressif, HuggingFace.
- **Navegador para testes:** Playwright/Chromium já vem instalado; use `--use-angle=swiftshader`.
- **Firmware da fechadura:** é testado nativamente com stubs (`firmware/teste_nativo/`), sem toolchain do ESP32.
