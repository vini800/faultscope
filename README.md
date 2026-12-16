# FaultScope Studio

**FaultScope Studio** é uma plataforma web *single-file* para análise de oscilografias e registros de perturbação no padrão IEEE COMTRADE (1991, 1999 e 2013). Toda a aplicação é executada localmente no navegador do usuário, sem necessidade de instalação ou envio de arquivos para servidores externos.

Acesse online: [https://www.vsmconsult.com.br](https://www.vsmconsult.com.br)

---

## Principais Funcionalidades

### 1. Oscilografia Interativa
- Leitura de registros **ASCII**, **BINARY**, **BINARY32** e **FLOAT32** (`.cfg`, `.dat`, `.inf`, `.zip` e `.zic`), incluindo suporte a `nrates = 0` e timestamps ausentes (`0xFFFFFFFF`).
- Carregamento via seleção de arquivos ou arrastar e soltar (*drag-and-drop*) para até duas oscilografias simultâneas.
- Grade de painéis flexível com divisões sucessivas horizontais e verticais (5+ colunas × 6+ linhas) e redimensionamento por divisores independentes.
- Canais analógicos, digitais e **canais calculados** (`fx` via fórmulas matemáticas, presets e derivadas) integrados diretamente aos gráficos analógicos e ao seletor de canais.
- Cursores sincronizados (Cursor A, Cursor B, medição $\Delta t$), zoom horizontal/vertical, arraste (*pan*), envoltória RMS ciclo a ciclo e movimentação de curvas entre gráficos via arrastar e soltar.
- Modo comparativo **Lado a Lado** (*side-by-side*) sincronizado entre dois registros.

### 2. Diagrama Fasorial e Componentes Simétricas
- Diagrama polar embutido sincronizado com os cursores (referência no Cursor A ou Cursor B).
- Detecção automática de fases (A/B/C, R/S/T, 1/2/3) e decomposição em **Componentes Simétricas** ($0, +, -$).
- Indicadores de desbalanço negativo e fator homopolar, exibição com **Mesmo Módulo** ($|-|$) e seleção individual de visibilidade para cada fasor.

### 3. Identificação e Localização de Faltas
- **Identificação:** classificação automática de fase sob defeito, múltiplos episódios, instante de início e extinção do arco elétrico.
- **Localização:** estimativa de distância à falta por impedância aparente e algoritmos de dois terminais (IEEE C37.114 / Novosel / Eriksson), com importação de topologia e grupos a partir de arquivos `.inf`.
- **Onda Viajante (TWFL):** análise dedicada de frentes de onda de alta frequência (*single-ended* e *double-ended*), calibração de comprimento de linha e velocidade de propagação.

### 4. Configurações, Relatório, Log e Exportação
- **Configurações:** parâmetros da linha ($R_1, X_1, R_0, X_0$, comprimento, rotação de fases) e conversão de relação primário/secundário (`cfg`, `primary`, `secondary`).
- **Relatório e Log:** geração de resumo técnico consolidado e log sequencial de auditoria dos cálculos realizados.
- **Exportação:** imagens em PNG (**Tema Escuro** e **Tema Claro** reais), dados da janela entre cursores em **CSV** (RFC 4180) e impressão / **Relatório PDF**.

---

## Arquitetura e Privacidade

- **Arquivo Único (100% Client-Side):** Todo o HTML, CSS e JavaScript residem em `index.html`, sem dependências externas de runtime.
- **Privacidade Total:** Os registros oscilográficos permanecem exclusivamente na estação de trabalho do usuário, funcionando inclusive offline ou em redes isoladas (*air-gapped*).

---

## Estrutura do Repositório

- `index.html`: Aplicação completa (interface, estilos, decodificador COMTRADE e motores de análise).
- `CNAME`: Configuração de domínio personalizado para publicação via GitHub Pages.
- `README.md`: Documentação geral do projeto.
- `LICENSE`: Termos de licenciamento MIT.

---

## Licença

Este projeto é disponibilizado sob os termos da licença [MIT](LICENSE).
