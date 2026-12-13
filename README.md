\# Micro-Pausas



Extensão minimalista para Chrome (Manifest V3) que sugere micro-tarefas de \*\*2 a 5 minutos\*\* para aproveitar intervalos curtos sem sobrecarga cognitiva — disponível tanto no \*\*popup\*\* quanto na \*\*nova aba\*\*.



\---



\## Funcionalidades



\- \*\*Sugestão em 1 clique:\*\* abre direto com uma única tarefa adequada ao tempo e à energia selecionados, com opções de \*\*Concluir\*\* (com desfazer rápido) ou \*\*Trocar\*\*.

\- \*\*Filtros rápidos:\*\* escolha a janela de tempo (`2 min`, `3 min`, `5 min` ou duração customizada na nova aba) e o nível de energia (`Baixa`, `Média` ou `Todas`).

\- \*\*Motor de seleção inteligente:\*\* algoritmo com cascata de \*fallback\* (correspondência exata → duração menor → relaxamento de recorrência → relaxamento de energia) e heurística anti-repetição para manter variedade.

\- \*\*Biblioteca pronta + personalizável:\*\* começa com 20 micro-tarefas pré-cadastradas e permite criar, pausar/reativar ou remover tarefas próprias.

\- \*\*Métricas sem pressão:\*\* acompanha tarefas concluídas e minutos aproveitados no dia e na semana atual, respeitando o fuso horário local.

\- \*\*100% local e privada:\*\* todos os dados ficam salvos em `chrome.storage.local`, sem contas, rastreamento ou envio para servidores externos.

\- \*\*Tema claro e escuro:\*\* adaptação automática à preferência do sistema.



\---



\## Stack Tecnológica



| Camada | Tecnologia |

|---|---|

| Interface | React + TypeScript |

| Estilização | Tailwind CSS v4 |

| Build \& Empacotamento | Vite 8 + `@crxjs/vite-plugin` |

| Plataforma | Chrome Extensions (Manifest V3) |

| Persistência | `chrome.storage.local` |

| Geração de Ícones | Node.js + `sharp` (SVG → PNG) |



\---



\## Estrutura do Projeto



```text

Micro-tasks-extension/

├── manifest.json                 # Manifesto MV3 da extensão

├── vite.config.ts                # Configuração Vite + CRXJS + Tailwind

├── scripts/

│   └── generate-icons.mjs        # Gera os PNGs (16, 32, 48, 128px) a partir de SVG

├── public/

│   └── icons/                    # Ícones compilados para o manifest

└── src/

&#x20;   ├── background/

&#x20;   │   └── service-worker.ts     # Inicialização e ciclo de vida MV3

&#x20;   ├── components/               # 6 componentes reutilizáveis de UI

&#x20;   │   ├── DurationSelector.tsx

&#x20;   │   ├── EnergyFilter.tsx

&#x20;   │   ├── HistoryCounter.tsx

&#x20;   │   ├── QuickTaskForm.tsx

&#x20;   │   ├── TaskLibraryView.tsx

&#x20;   │   └── TaskSuggestionCard.tsx

&#x20;   ├── data/

&#x20;   │   └── presetTasks.ts        # 20 micro-tarefas iniciais

&#x20;   ├── hooks/

&#x20;   │   └── useMicroTasks.ts      # Estado sincronizado com chrome.storage.local

&#x20;   ├── lib/

&#x20;   │   ├── selector.ts           # Motor de seleção e fallbacks

&#x20;   │   ├── stats.ts              # Cálculo de estatísticas diárias/semanais

&#x20;   │   └── storage.ts            # Camada de persistência local

&#x20;   ├── newtab/

&#x20;   │   ├── index.html

&#x20;   │   └── NewTabApp.tsx         # Experiência minimalista de Nova Aba

&#x20;   ├── popup/

&#x20;   │   ├── index.html

&#x20;   │   └── PopupApp.tsx          # Experiência compacta no Popup

&#x20;   └── types/

&#x20;       └── microtasks.ts         # Tipos de domínio (MicroTask, CompletionLog, Preferences)

```



\---



\## Como Rodar Localmente



\### Pré-requisitos

\- Node.js 20+

\- Google Chrome (ou navegador baseado em Chromium, como Edge ou Brave)



\### Passo a passo



1\. \*\*Clone o repositório e instale as dependências:\*\*

&#x20;  ```bash

&#x20;  git clone \[https://github.com/seu-usuario/micro-tasks-extension.git](https://github.com/seu-usuario/micro-tasks-extension.git)

&#x20;  cd micro-tasks-extension

&#x20;  npm install

&#x20;  ```



2\. \*\*Gere os ícones da extensão (caso `public/icons/` esteja vazio):\*\*

&#x20;  ```bash

&#x20;  node scripts/generate-icons.mjs

&#x20;  ```



3\. \*\*Compile a extensão para gerar a pasta `dist/`:\*\*

&#x20;  ```bash

&#x20;  npm run build

&#x20;  ```



4\. \*\*Carregue no Chrome:\*\*

&#x20;  - Acesse `chrome://extensions/`

&#x20;  - Ative o \*\*Modo do desenvolvedor\*\* (canto superior direito)

&#x20;  - Clique em \*\*Carregar sem compactação\*\* (\*Load unpacked\*)

&#x20;  - Selecione a pasta \*\*`dist/`\*\* dentro do projeto



> \*\*Importante:\*\* carregue sempre a pasta `dist/`, nunca a raiz do projeto, pois o Chrome precisa dos arquivos `.js` compilados pelo Vite.



\---



\## Scripts Disponíveis



| Comando | Descrição |

|---|---|

| `npm run dev` | Inicia o modo de desenvolvimento com recarregamento via CRXJS |

| `npm run build` | Valida tipos com TypeScript (`tsc --noEmit`) e gera o pacote em `dist/` |

| `npm run typecheck` | Executa apenas a verificação de tipos |

| `node scripts/generate-icons.mjs` | Gera os ícones PNG em `public/icons/` |



\---



\## Privacidade



A extensão solicita apenas a permissão `storage` para guardar suas micro-tarefas, preferências e histórico diretamente no navegador (`chrome.storage.local`). Nenhuma requisição externa é realizada.



\---



\## Licença



Distribuído sob a licença \[MIT](LICENSE).

