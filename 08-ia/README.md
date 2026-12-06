# 8. Registro de Uso de Inteligência Artificial (`ia.md`)

- **Ferramenta utilizada:** Google Gemini
- **Objetivo geral:** Apoiar todo o ciclo de desenvolvimento do estudo de caso do **Ventoy (v1.1.18)**, abrangendo desde o refinamento do backlog e definição do *Minimum Viable Product* (MVP) até a ajuda para questões ortográficas e melhoria nos textos, localizações de trechos relevantes do código-fonte, ajuda no design dos diagramas, a implementação técnica na API Win32 em C (`WinDialog.c`, `Ventoy2Disk.rc` e `resource.h`), compilação via MSBuild e organização do fluxo colaborativo no GitHub.

---

## 1. Prompts Principais e Resultados Aplicados

### 1.1 Refinamento e Fatiamento de Histórias de Usuário (Interface Inicial)
- **Objetivo:** Ajustar a granularidade do backlog, decompondo a visão macro (Épico) em histórias de usuário específicas mapeadas diretamente para os botões e ações da interface do `Ventoy2Disk` (v1.1.18).
- **Prompt utilizado:**
  > *"A partir da interface inicial, preciso criar algumas histórias de usuário. Formulei a seguinte até o momento: Como técnico de suporte, eu quero criar uma solução híbrida que contenha um pen drive multiboot com imagens Debian e Windows com suas versões mais recentes e a integração com um ambiente de implantação em rede (PXE/Multicast), para facilitar a instalação e manutenção de computadores offline utilizando meu pen drive bootável ou realizar a instalação de um SO específico via rede. Eu fiz algumas outras mas o professor disse que cada botão da interface do usuário é uma história de usuário. Estamos na versão 1.1.18, me recomende algumas outras histórias baseado nisso."*
- **Resultado utilizado:** Separação entre o objetivo macro do sistema (Épico) e as histórias granulares vinculadas aos controles da tela inicial (*Instalar*, *Atualizar*, *Estilo de Partição MBR/GPT* e *Suporte a Inicialização Segura*).

---

### 1.2 Redirecionamento da Proposta de Evolução e Definição do MVP
- **Objetivo:** Realizar um pivô estratégico no escopo do MVP após validação com o docente, migrando de uma alteração complexa na estrutura de particionamento em baixo nível para uma melhoria viável e focada na usabilidade da interface gráfica.
- **Prompt utilizado:**
  > *"Perguntei para o professor e ele disse que não dá pra fazer isso. Ele disse que o MVP pode ser algo mais simples, relacionado à interface, e não algo revolucionário. O que temos? Pensei em fazer um tutorial que explica cada coisa para leigos."*
- **Resultado utilizado:** Definição do MVP focado na implementação de ícones de ajuda (`?`) e balões explicativos (*tooltips*) nativos na interface do `Ventoy2Disk` para orientar usuários iniciantes sobre as funções principais (*Instalar*, *Atualizar* e *MBR/GPT*).

---

### 1.3 Delimitação Técnica do MVP (Discovery)
- **Objetivo:** Estruturar formalmente a proposta de evolução, critérios de corte e arquivos-alvo no código-fonte.
- **Prompt utilizado:**
  > *"Como estruturar uma proposta de evolução e um Produto Mínimo Viável (MVP) de usabilidade para o Ventoy2Disk (implementação de balões de ajuda explicativos/tooltips nas opções MBR, GPT e Secure Boot) com base nas discussões da comunidade?"*
- **Resultado utilizado:** Delimitação do escopo do MVP nos três controles críticos da tela principal (`Install`, `Update` e `MBR/GPT`), definição explícita do que ficou fora de escopo (idiomas secundários, `Secure Boot` no menu secundário e opções avançadas) e mapeamento dos arquivos impactados (`WinDialog.c`, `Ventoy2Disk.rc` e `resource.h`).

---

### 1.4 Implementação Técnica na API Win32 (`WinDialog.c`, `Ventoy2Disk.rc` e `resource.h`)
- **Objetivo:** Codificar os controles estáticos e balões explicativos nativos diretamente na interface C/Win32 do `Ventoy2Disk`.
- **Prompt utilizado:**
  > *"Como implementar ícones de interrogação (?) e balões explicativos (tooltips nativos Win32 com `TOOLTIPS_CLASS` e `TTS_BALLOON`) acoplados aos controles `Install`, `Update` e estilo de partição (`MBR/GPT`) na janela `IDD_DIALOG1` do Ventoy2Disk?"*
- **Resultado utilizado:**
  - Criação das constantes dos controles estáticos (`IDC_STATIC_TIP_INSTALL`, `IDC_STATIC_TIP_UPDATE` e `IDC_STATIC_TIP_PARTSTYLE`) no arquivo `resource.h`;
  - Adição dos elementos visuais `LTEXT "?"` com a flag `SS_NOTIFY` no diálogo `IDD_DIALOG1` em `Ventoy2Disk.rc`;
  - Instanciação da janela `TOOLTIPS_CLASS` e registro das estruturas `TOOLINFO` via `TTM_ADDTOOL` no evento `WM_INITDIALOG` de `WinDialog.c`.

---

### 1.5 Compilação e Validação do Executável no Windows
- **Objetivo:** Configurar o ambiente de build nativo para compilar e testar as alterações localmente.
- **Prompt utilizado:**
  > *"Como compilar o projeto Ventoy2Disk (`v1.1.18`) no Windows utilizando o Visual Studio 2022 Build Tools (`msbuild`) para testar e validar os novos tooltips na interface?"*
- **Resultado utilizado:** Ajustes de configuração e comandos de compilação para gerar o binário `Ventoy2Disk.exe` (`Release | x64`), possibilitando validar o disparo dos balões explicativos ao passar o cursor do mouse sobre os ícones `?` e coletar as capturas de tela de evidência.

---

### 1.6 Fluxo Colaborativo no GitHub (Branch, Pull Request e Code Review)
- **Objetivo:** Organizar o versionamento e a revisão em dupla conforme as boas práticas de Engenharia de Software.
- **Prompt utilizado:**
  > *"Como organizar a entrega da intervenção no GitHub em dupla, configurando a branch `feat(ui)`, vinculando o segundo integrante como Reviewer para aprovação oficial do Pull Request e integrando o merge na `master`?"*
- **Resultado utilizado:** Estruturação do fork [`pimenteldavinci/Ventoy`](https://github.com/pimenteldavinci/Ventoy), abertura do Pull Request na branch `feat(ui)` com descrição técnica e prints anexados, registro da revisão aprovada pela integrante `gabriely-prado` e vinculação na pasta `06-implementacao/` deste repositório.

---

### 1.7 Síntese e Refino do Objetivo do Projeto

* **Objetivo:** Tornar a descrição do objetivo do projeto mais concisa, direta, melhorando a ortografia e verificando a fluidez do texto
* **Prompt utilizado:**
  > "Preciso reescrever o objetivo do README nosso projeto de Engenharia de Software sobre o Ventoy (v1.1.18) para que fique um pouco mais curto do o atual, sem divagações e verificando a ortografia.
* **Resultado utilizado:** Redação e correção final enxuta do objetivo geral e da proposta de evolução do `Ventoy`.
  
---

### 1.8 Ajuda na melhora Design da Diagramação e Refino Estrutural (PlantUML e Mermaid)

* **Objetivo:** Corrigir falhas de layout e alinhar a semântica do diagrama de Classe (v1.1.18) à notação de Sommerville.
* **Prompt utilizado:**
  > *"Estamos modelando o Ventoy em PlantUML. Preciso ajustar o layout para evitar sobreposição de rótulos e melhorar o espaçamento, além de corrigir o diagrama de classes: remover a relação direta entre Ventoy2DiskUI e StorageDevice, que não existe no diagrama base enviado, e expandir ImageFile para contemplar todos os tipos de imagem que o Ventoy trababalha como IsoImage, WimImage, ImgImage, VhdImage e EfiImage. "*
* **Resultado utilizado:** Códigos PlantUML corrigidos e renderizados com separação clara entre interface, núcleo (`VentoyCore`/`BootMenu`) e abstração de imagens.

---

### 1.9 Localização de Estruturas e Rastreabilidade no Código-Fonte

* **Objetivo:** Identificar funções, constantes e structs  no repositório oficial do `Ventoy` para comprovar a correspondência entre os diagramas UML e o código em C.
* **Prompt utilizado:**
  > *"Preciso realizar a rastreabilidade do trabalho de engenharia de software. Para isso, me ajude a localizar no repositório oficial as constantes de imagem de boot, rotinas de limpeza de disco e as structs de mapeamento de chunks e parâmetros do GRUB2."*
* **Resultado utilizado:** Mapeamento direto das evidências no código: constantes `VENTOY_FILE_BOOT_IMG`, `VENTOY_FILE_CORE_IMG` e `VENTOY_FILE_DISK_IMG` em `Ventoy2Disk.h`; função `DISK_CleanDisk` em `Ventoy2Disk/Ventoy2Disk/DiskService.c` (linhas 46–57); e as structs `ventoy_img_chunk`, `ventoy_grub_param` e `ventoy_image_desc` em `GRUB2/MOD_SRC/grub-2.04/include/grub/ventoy.h`.

---

## 2. Abordagens e Resultados Descartados

Durante o processo de refinamento técnico e validação de escopo junto ao docente, determinadas propostas e modelagens iniciais foram descartadas por critérios de viabilidade, aderência metodológica ou risco técnico:

### 2.1 Propostas de Evolução e Escopo de MVP Descartadas
- **Conversão não destrutiva de partições (`MBR` $\rightarrow$ `GPT`) no botão "Atualizar":**
  - **Motivo do descarte:** Envolve manipulação de baixo nível em tabelas de partição, setores físicos do disco e sistemas de arquivos (`exFAT`/`NTFS`), apresentando alto risco de corrupção de dados e complexidade incompatível com o escopo enxuto de um MVP para a disciplina.
- **Adoção exclusiva do esquema de particionamento `MBR`:**
  - **Motivo do descarte:** Restringe a compatibilidade com hardware moderno (ambientes UEFI nativos) e impõe a limitação física de discos de até 2 TB, contrariando as demandas atuais de suporte técnico.
- **Verificação integrada de integridade (*Checksum* `SHA-256`) na tela inicial:**
  - **Motivo do descarte:** Embora tecnicamente viável, foi preterida em favor da melhoria de usabilidade com ícones de ajuda (`?`) e balões explicativos (*tooltips*), que resolvem de forma mais imediata a dificuldade de usuários iniciantes na configuração inicial do dispositivo.

### 2.2 Abordagens de Interface e Cobertura Descartadas no MVP
- **Tutorial interativo passo a passo (*Wizard*) com múltiplas telas:**
  - **Motivo do descarte:** Exigiria alterações estruturais extensas no fluxo de janelas nativas do `Ventoy2Disk` (C/Win32), sendo substituído pelos balões explicativos (*tooltips*) nativos e controles `?` diretamente nos elementos já existentes da tela principal.
- **Tooltips para todas as opções avançadas e tradução dinâmica via `languages.json`:**
  - **Motivo do descarte:** Removidos desta primeira entrega para manter o recorte enxuto, viável e testável dentro do cronograma do MVP.

### 2.3 Granularidade Inicial das Histórias de Usuário
- **Histórias macro e abrangentes (ex.: *"criar uma solução híbrida multiboot + PXE"* em uma única história):**
  - **Motivo do descarte:** Descartada como história de usuário operacional por englobar múltiplas funcionalidades distintas em um único item. O escopo foi reclassificado como **Épico** e fatiado em histórias menores, correspondentes a cada ação ou botão específico da interface gráfica.

---

### 2.4 Caminhos e Localização Errada de Structs e Constantes

* **Objetivo:** Registrar as correções manuais feitas durante a rastreabilidade arquitetural do `Ventoy` (v1.1.18), descartando caminhos de diretório e arquivos sugeridos incorretamente pela IA antes da validação final no repositório.
* **Prompt utilizado:**
  > "Esse caminho está errado, essa pasta/arquivo não existe nessa estrutura no repositório oficial do Ventoy. O caminho certo para o cabeçalho do GRUB2 é `GRUB2/MOD_SRC/grub-2.04/include/grub/ventoy.h`, e não o diretório que você indicou.
  
  >  "As structs `ventoy_img_chunk`, `ventoy_grub_param` e `ventoy_image_desc`, e as constantes que comprovam não estão localizadas nesse arquivo que você apontou."*
* **Resultado descartado:**
  * Sugestões de caminhos abreviados ou inexistentes na árvore de diretórios do `GRUB2` e do `Ventoy2Disk` que não correspondiam à estrutura real do GitHub (`GRUB2/MOD_SRC/grub-2.04/include/grub/ventoy.h` e `Ventoy2Disk.h`).
  * Atribuição incorreta das declarações das structs (`ventoy_img_chunk`, `ventoy_grub_param`, `ventoy_image_desc`) e das constantes de imagem de boot (`VENTOY_FILE_*`) a arquivos `.c` ou módulos trocados.

## 3. Verificação e Validação das Informações

Todas as sugestões técnicas geradas com apoio da IA foram inspecionadas diretamente no código-fonte oficial do Ventoy (`v1.1.18`), compiladas localmente via Visual Studio 2022 Build Tools (`msbuild`) e validadas na execução real do `Ventoy2Disk.exe` em ambiente Windows 11, com as evidências registradas no Pull Request e na pasta `06-implementacao/` deste repositório.
