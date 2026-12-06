# CSI412 - Software _archaelogy_ - Investigando, compreendendo e evoluindo o Ventoy

Trabalho prático da disciplina de **Engenharia de Software 1**, no semestre 2026/2 com o professor Igor Muzetti Pereira.

### Integrantes 

  * Gabriely Prado Santos - 25.2.8032
  * Guilherme Ferreira Pimentel - 25.2.8017

  ## Software Analisado

O software escolhido  foi o Ventoy , ferramenta _open source_ voltada para a criação de unidades USB inicializáveis (multiboot) para arquivos de imagem como ISO, WIM, IMG, VHD(X) e EFI. O Ventoy permite inicializar múltiplos sistemas operacionais diretamente através de um único dispositivo de armazenamento sem que haja a necessidade de reformatar a unidade para cada nova unidade.

* <b>Repositório Original:</b> https://github.com/ventoy/Ventoy.
* <b>Versão Analisada: </b> `v1.1.18` - versão mais recente até o momento da realização do trabalho.
* <b>Lincença: </b> O Ventoy utiliza a GPLv3 (GNU General Public License v.3.0)
* <b>Site  Oficial e Documentação: </b>ht

### Objetivo do Trabalho

Explorar o funcionamento interno do **Ventoy** como novos integrantes da equipe de desenvolvimento: mapear o problema solucionado, o perfil dos usuários, os requisitos, a arquitetura e a dinâmica do projeto com base nos artefatos do repositório existente, além de realizar uma especificação, modelagem do sistema e pensar em uma proposta de evolução para o _open source_ Ventoy.

###  Proposta de Evolução: 

* <b> Problema: </b> A interface inicial do Ventoy exibe termos técnicos com *MBR*, *GPT*, *SecureBoot* e *Partition Configuration* sem nenhuma descrição visual ou aviso explicativo, levando usuários iniciantes a escolherem configurações não compatíveis com os seus computadores ou a cometerem erros durante a criação do pendrive.
* <b>Evidência: </b> [Ventoy Discussion #1807](https://github.com/ventoy/Ventoy/discussions/1807).
* <b> Solução Proposta: </b> Implementação de balões explicativos *(tooltips)* ao passar o mouse sobre os 3 controles críticos da tela principal na versão Windows (**Instalar**, **Atualizar** e na na escolha de **Estilo de Partição: MBR/GPT**). A solução vai exibir uma linguagem simples (português e inglês) explicando o que cada opção faz quando o usuário utiliza.
* <b>Benefício esperado: </b> Redução de erros de configurações por usuários leigos, menor dependência de tutoriais externos e garantir maior usabilidade e segurança para o usuário executar a formatação.

## Instruções para Executar a Intervenção

A intervenção experimental (balões explicativos / *tooltips* nativos Win32) foi implementada no fork [`pimenteldavinci/Ventoy`](https://github.com/pimenteldavinci/Ventoy) (branch `feat(ui)`), nos arquivos `WinDialog.c`, `Ventoy2Disk.rc` e `resource.h` dentro de `Ventoy2Disk/Ventoy2Disk/`.

### 1. Pré-requisitos
* Sistema operacional **Windows 10 ou 11**;
* **Visual Studio 2022** (ou *Visual Studio 2022 Build Tools*) com a carga de trabalho **Desenvolvimento para desktop com C++** (`msbuild` e SDK do Windows);
* Pacote oficial extraído do **Ventoy 1.1.18 para Windows** (`ventoy-1.1.18-windows.zip`), contendo as pastas auxiliares (`boot/`, `ventoy/`, `plugin/`, etc.);
* **Git** para clonar o repositório.

### 2. Clonar o repositório da intervenção
```bash
git clone -b feat(ui) [https://github.com/pimenteldavinci/Ventoy.git](https://github.com/pimenteldavinci/Ventoy.git)
cd Ventoy/Ventoy2Disk
```
Ou pela interface do Visual Studio: abra o arquivo Ventoy2Disk.sln, selecione a configuração Release (x64 ou Win32) na barra superior e pressione Ctrl + Shift + B (Build Solution).

### 3. Compilar o Ventoy2Disk_X64.exe
Pelo terminal (Developer Command Prompt for VS 2022):

DOS
```bash
msbuild Ventoy2Disk.sln /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143
Ou pela interface do Visual Studio: abra o arquivo Ventoy2Disk.sln, selecione a configuração Release (x64 ou Win32) na barra superior e pressione Ctrl + Shift + B (Build Solution).
```

### 4. Substituir o executável na release oficial e testar
Localize o binário recém-compilado na pasta de saída (Ventoy2Disk\x64\Release\Ventoy2Disk_X64.exe).

Copie esse Ventoy2Disk_X64.exe e cole-o dentro da pasta extraída da release oficial (ventoy-1.1.18\). O binário depende das pastas boot/ e ventoy/ desse diretório para carregar a interface e os idiomas.

Execute o Ventoy2Disk_X64.exe a partir dessa pasta e posicione o cursor do mouse sobre os ícones ? ao lado dos controles Instalar, Atualizar e do indicador de Estilo de Partição (MBR/GPT) para visualizar os balões explicativos.

5. Como Inspecionar ou Baixar Apenas os Arquivos Alterados
Caso deseje visualizar ou extrair somente os 3 arquivos modificados pela intervenção (WinDialog.c, Ventoy2Disk.rc e resource.h) sem navegar por toda a árvore do projeto:

Pelo navegador (GitHub):

Ventoy2Disk/Ventoy2Disk/resource.h — Constantes dos novos controles (IDC_STATIC_TIP_INSTALL, IDC_STATIC_TIP_UPDATE, IDC_STATIC_TIP_PARTSTYLE).

Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.rc — Inclusão dos ícones ? (LTEXT com SS_NOTIFY) na janela principal IDD_DIALOG1.

Ventoy2Disk/Ventoy2Disk/WinDialog.c — Inicialização da janela TOOLTIPS_CLASS e registro dos balões no WM_INITDIALOG.

Pelo terminal (dentro do repositório clonado):
Para listar exatamente os arquivos modificados ou visualizar as alterações linha a linha:

Bash
git diff --name-only e2a6664~1 HEAD
git show e2a6664
