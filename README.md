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

## Instruções para Execução da Intervenção

A intervenção experimental, composta pela implementação de balões explicativos (*tooltips*) nativos da API Win32, está disponível no fork [pimenteldavinci/Ventoy](https://github.com/pimenteldavinci/Ventoy), na branch [`feat/ui`](https://github.com/pimenteldavinci/Ventoy/tree/feat/ui).

As modificações foram realizadas nos seguintes arquivos:

- `WinDialog.c`
- `Ventoy2Disk.rc`
- `resource.h`

Todos localizados no diretório `Ventoy2Disk/Ventoy2Disk/`.

## 1. Pré-requisitos

Para executar a intervenção, são necessários:

- **Sistema operacional:** Windows 10 ou 11;
- **Visual Studio 2022** ou Visual Studio 2022 Build Tools, com a carga de trabalho **Desenvolvimento para desktop com C++**, incluindo MSBuild e Windows SDK;
- **Git** instalado;
- Pacote oficial do [Ventoy 1.1.18 para Windows](https://github.com/ventoy/Ventoy/releases/tag/v1.1.18), extraído em um diretório local.

> **Observação:** O pacote oficial é necessário para disponibilizar os diretórios auxiliares utilizados pelo programa, como `boot/`, `ventoy/` e `plugin/`.

## 2. Clonagem do repositório

Clone o repositório diretamente na branch que contém a intervenção:

```bash
git clone -b "feat(ui)" https://github.com/pimenteldavinci/Ventoy.git
cd Ventoy/Ventoy2Disk
```

Após a clonagem, será necessário manter dois diretórios: um contendo o código-fonte do projeto e outro contendo os arquivos da versão oficial do Ventoy.

Uma possível organização é:

```text
Projetos/
├── Ventoy/
│   └── Ventoy2Disk/
│       └── ...
│
└── ventoy-1.1.18/
    ├── boot/
    ├── plugin/
    ├── ventoy/
    └── Ventoy2Disk_X64.exe
```

Os diretórios podem estar em outros locais, desde que sejam identificados corretamente durante as próximas etapas.

## 3. Compilação

A compilação pode ser realizada pelo terminal.

### 3.1. Dentro do terminal

Abra o **Developer Command Prompt for VS 2022**, navegue até o diretório `Ventoy/Ventoy2Disk` e execute:

```bash
cd /d "%USERPROFILE%\Ventoy\Ventoy2Disk"
msbuild Ventoy2Disk.sln /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143
```

### 3.2. Localização do executável compilado

Após a compilação bem-sucedida, o executável estará disponível no diretório de saída:

```text
Ventoy/Ventoy2Disk/x64/Release/Ventoy2Disk_X64.exe
```

Esse é o arquivo que deverá substituir o executável original da versão oficial.

## 4. Substituição do executável e execução

Com o executável compilado em mãos, siga os procedimentos abaixo:

1. Acesse o diretório onde o pacote oficial do Ventoy 1.1.18 foi extraído (para encontrar a pasta onde se localiza o .exe, execute no terminal: `%USERPROFILE%\Ventoy\Ventoy2Disk\x64\Release`).
2. Localize o arquivo original `Ventoy2Disk_X64.exe`.
3. Faça uma cópia de segurança do executável original, caso queira restaurá-lo posteriormente.
4. Copie o executável recém-compilado para esse diretório, substituindo o arquivo original.
5. Execute o arquivo `Ventoy2Disk_X64.exe` a partir do diretório da versão oficial.

> **Atenção:** Substitua somente o executável `Ventoy2Disk_X64.exe`. Não remova nem altere os demais diretórios do pacote original, como `boot/`, `ventoy/` e `plugin/`, pois eles são necessários para o funcionamento adequado do programa.

### 4.1. Verificação da intervenção

Com o programa aberto, posicione o cursor do mouse sobre os ícones de interrogação (`?`) localizados ao lado dos seguintes controles:

- **Instalar:** apresenta informações explicativas sobre a operação de instalação;
- **Atualizar:** apresenta informações explicativas sobre a operação de atualização;
- **Estilo de Partição (MBR/GPT):** apresenta informações sobre os estilos de particionamento disponíveis.

Os balões explicativos deverão aparecer automaticamente quando o cursor permanecer sobre os respectivos ícones.

## 5. Inspeção das alterações

Caso deseje consultar individualmente os arquivos modificados pela intervenção, acesse os links abaixo:

| Arquivo | Descrição |
| :--- | :--- |
| [`resource.h`](https://github.com/pimenteldavinci/Ventoy/blob/feat/ui/Ventoy2Disk/Ventoy2Disk/resource.h) | Declaração das constantes dos novos controles (`IDC_STATIC_TIP_INSTALL`, `IDC_STATIC_TIP_UPDATE` e `IDC_STATIC_TIP_PARTSTYLE`). |
| [`Ventoy2Disk.rc`](https://github.com/pimenteldavinci/Ventoy/blob/feat/ui/Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.rc) | Inclusão dos ícones de interrogação (`?`) na janela principal, utilizando controles `LTEXT` com `SS_NOTIFY`. |
| [`WinDialog.c`](https://github.com/pimenteldavinci/Ventoy/blob/feat/ui/Ventoy2Disk/Ventoy2Disk/WinDialog.c) | Inicialização da janela `TOOLTIPS_CLASS` e registro dos balões explicativos durante a mensagem `WM_INITDIALOG`. |

### 5.1. Pelo terminal

Dentro do repositório clonado, execute os seguintes comandos para consultar os arquivos modificados e visualizar as alterações:

```bash
# Lista os arquivos modificados em relação ao commit de referência
git diff --name-only e2a6664~1 HEAD

# Exibe as alterações introduzidas pelo commit
git show e2a6664
```

## 6. Solução de problemas

Caso ocorram problemas durante a compilação ou execução, verifique os seguintes pontos:

| Problema | Possível solução |
| :--- | :--- |
| Erro durante a compilação | Verifique se o Visual Studio possui a carga de trabalho **Desenvolvimento para desktop com C++** e o Windows SDK instalados. |
| Executável não encontrado | Verifique se a compilação foi concluída com sucesso e se a configuração e a plataforma selecionadas correspondem ao caminho de saída utilizado. |
| Programa não inicia corretamente | Verifique se o executável compilado está no diretório da versão oficial do Ventoy, junto às pastas auxiliares necessárias. |
| Balões explicativos não aparecem | Verifique se o executável utilizado é o compilado a partir da branch `feat/ui` e se os arquivos modificados foram incluídos na compilação. |

---

**Nota:** Esta intervenção é experimental e foi desenvolvida sobre o Ventoy 1.1.18. Para reproduzir os resultados, recomenda-se utilizar a mesma versão do código-fonte e do pacote oficial.
