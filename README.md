# Micro-Pausas

Extensão minimalista para Chrome (Manifest V3) que sugere micro-tarefas de **2 a 5 minutos** para aproveitar intervalos curtos sem sobrecarga cognitiva — disponível tanto no **popup** quanto na **nova aba**.

---

## Funcionalidades

- **Sugestão em 1 clique:** abre direto com uma única tarefa adequada ao tempo e à energia selecionados, com opções de **Concluir** (com desfazer rápido) ou **Trocar**.
- **Filtros rápidos:** escolha a janela de tempo (`2 min`, `3 min`, `5 min` ou duração customizada na nova aba) e o nível de energia (`Baixa`, `Média` ou `Todas`).
- **Motor de seleção inteligente:** algoritmo com cascata de *fallback* (correspondência exata → duração menor → relaxamento de recorrência → relaxamento de energia) e heurística anti-repetição para manter variedade.
- **Biblioteca pronta + personalizável:** começa com 20 micro-tarefas pré-cadastradas e permite criar, pausar/reativar ou remover tarefas próprias.
- **Métricas sem pressão:** acompanha tarefas concluídas e minutos aproveitados no dia e na semana atual, respeitando o fuso horário local.
- **100% local e privada:** todos os dados ficam salvos em `chrome.storage.local`, sem contas, rastreamento ou envio para servidores externos.
- **Tema claro e escuro:** adaptação automática à preferência do sistema.

---

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Interface | React + TypeScript |
| Estilização | Tailwind CSS v4 |
| Build & Empacotamento | Vite 8 + `@crxjs/vite-plugin` |
| Plataforma | Chrome Extensions (Manifest V3) |
| Persistência | `chrome.storage.local` |
| Geração de Ícones | Node.js + `sharp` (SVG → PNG) |

---

## Estrutura do Projeto

```text
Micro-tasks-extension/
├── manifest.json                 # Manifesto MV3 da extensão
├── vite.config.ts                # Configuração Vite + CRXJS + Tailwind
├── scripts/
│   └── generate-icons.mjs        # Gera os PNGs (16, 32, 48, 128px) a partir de SVG
├── public/
│   └── icons/                    # Ícones compilados para o manifest
└── src/
    ├── background/
    │   └── service-worker.ts     # Inicialização e ciclo de vida MV3
    ├── components/               # 6 componentes reutilizáveis de UI
    │   ├── DurationSelector.tsx
    │   ├── EnergyFilter.tsx
    │   ├── HistoryCounter.tsx
    │   ├── QuickTaskForm.tsx
    │   ├── TaskLibraryView.tsx
    │   └── TaskSuggestionCard.tsx
    ├── data/
    │   └── presetTasks.ts        # 20 micro-tarefas iniciais
    ├── hooks/
    │   └── useMicroTasks.ts      # Estado sincronizado com chrome.storage.local
    ├── lib/
    │   ├── selector.ts           # Motor de seleção e fallbacks
    │   ├── stats.ts              # Cálculo de estatísticas diárias/semanais
    │   └── storage.ts            # Camada de persistência local
    ├── newtab/
    │   ├── index.html
    │   └── NewTabApp.tsx         # Experiência minimalista de Nova Aba
    ├── popup/
    │   ├── index.html
    │   └── PopupApp.tsx          # Experiência compacta no Popup
    └── types/
        └── microtasks.ts         # Tipos de domínio (MicroTask, CompletionLog, Preferences)
```

---

## Como Rodar Localmente

### Pré-requisitos
- Node.js 20+
- Google Chrome (ou navegador baseado em Chromium, como Edge ou Brave)

### Passo a passo

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone [https://github.com/seu-usuario/micro-tasks-extension.git](https://github.com/seu-usuario/micro-tasks-extension.git)
   cd micro-tasks-extension
   npm install
   ```

2. **Gere os ícones da extensão (caso `public/icons/` esteja vazio):**
   ```bash
   node scripts/generate-icons.mjs
   ```

3. **Compile a extensão para gerar a pasta `dist/`:**
   ```bash
   npm run build
   ```

4. **Carregue no Chrome:**
   - Acesse `chrome://extensions/`
   - Ative o **Modo do desenvolvedor** (canto superior direito)
   - Clique em **Carregar sem compactação** (*Load unpacked*)
   - Selecione a pasta **`dist/`** dentro do projeto

> **Importante:** carregue sempre a pasta `dist/`, nunca a raiz do projeto, pois o Chrome precisa dos arquivos `.js` compilados pelo Vite.

---

## Scripts Disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o modo de desenvolvimento com recarregamento via CRXJS |
| `npm run build` | Valida tipos com TypeScript (`tsc --noEmit`) e gera o pacote em `dist/` |
| `npm run typecheck` | Executa apenas a verificação de tipos |
| `node scripts/generate-icons.mjs` | Gera os ícones PNG em `public/icons/` |

---

## Privacidade

A extensão solicita apenas a permissão `storage` para guardar suas micro-tarefas, preferências e histórico diretamente no navegador (`chrome.storage.local`). Nenhuma requisição externa é realizada.

---

## Licença

Distribuído sob a licença [MIT](LICENSE).
