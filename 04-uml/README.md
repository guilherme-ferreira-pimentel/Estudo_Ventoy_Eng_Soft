# 4. UML e Compreensão do Sistema

Este documento apresenta os diagramas da **Linguagem de Modelagem Unificada (UML)** utilizados para representar a arquitetura e o comportamento dinâmico do Ventoy, uma solução Open Source para inicialização de multiboot de imagens.

## 4.1 Diagrama de Contexto 
<p align="center">
<img width="600" height="350" alt="Diagrama de contexto Ventoy-2026-12-05-162409" src="https://github.com/user-attachments/assets/a055101e-7419-4e37-a133-d999f8f254c8" />
<br>
  <strong>Fonte:</strong> Elaborado pelos autores, 2026.
</p>


O diagrama representa a integração entre o sistema Ventoy e o Sistema Operacional instalado na máquina. Nele, o Sistema Operacional é apresentado como um sistema externo que fornece os recursos necessários para a execução do instalador e a preparação do pendrive para utilização do Ventoy.

Essa integração também pode ser identificada no código-fonte (**Ventoy2Disk/Ventoy2Disk/DiskService.c], linhas 46 a 57**), que demonstra que o instalador não realiza diretamente as operações sobre o dispositivo, mas utiliza interfaces nativas disponibilizadas pelo Sistema Operacional. No Windows, por exemplo, é utilizada a função DISK_CleanDisk para receber o identificador da unidade e atribui a limpeza das partições internas do próprio Windows.

**Demonstração da localização no código-fonte utilizando do caminho listado acima para exemplificar :**
<p align="centro">
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/3ebe4821-3d83-412e-b696-74c420c86421" />
</p>

## 4.2 Diagrama de Classe
<p align="center">
<img width="1100" height="500" alt="diagr4-clas" src="https://github.com/user-attachments/assets/43e698df-ebbc-4167-984e-4708e4c6d5f8" />
<br>
  <strong>Fonte:</strong> Elaborado pelos autores, 2026.
</p>


O diagrama de classes modela a arquitetura do Ventoy adaptando seus módulos e estruturas procedurais em C para o paradigma de orientação a objetos. Nesse modelo, a interface de provisionamento (**`InterfaceInstalador`**) é desacoplada do motor de inicialização (**`NucleoVentoy`**), que gerencia a classe abstrata **`ArquivoImagem`** e suas especializações (**`ImagemIso`**, **`ImagemWim`**, **`ImagemImg`**, **`ImagemVhd`** e **`ImagemEfi`**) para carregar diferentes formatos de mídia diretamente, conforme documentado no [`README.md`](https://github.com/ventoy/Ventoy/blob/v1.1.18/README.md) oficial do projeto.

#### 1. Separação do Provisionamento (`InterfaceInstalador`)
A classe **`InterfaceInstalador`** é comprovada no código-fonte de [`Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.c`](https://github.com/ventoy/Ventoy/blob/v1.1.18/Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.c):
* **Listagem de unidades (`+listarUnidades()`):** Implementada pelas funções `Ventoy2DiskInit` e `FilterPhysicalDrive`, que enumeram e filtram os dispositivos físicos USB conectados ao sistema hospedeiro.
* **Validação de particionamento e sistema de arquivos (`estiloParticao` / `sistemaArquivos`):** Realizada por `IsVentoyPhyDrive` (que identifica `MBR` ou `GPT` por meio da assinatura `"EFI PART"` e da flag `0xEE`) e `GetVentoyFsNameInPhyDrive` (que verifica `exFAT`, `NTFS` e `FAT32`).
* **Desacoplamento:** Evidencia que o módulo atua exclusivamente na preparação e no diagnóstico do dispositivo físico no sistema operacional hospedeiro, sem executar rotinas de carregamento de imagens, responsabilidade isolada no **`NucleoVentoy`**.

#### 2. Gerenciamento de Imagens (`NucleoVentoy` e `ArquivoImagem`)
No código do bootloader, a relação entre o núcleo de boot e as imagens é comprovada em [`GRUB2/MOD_SRC/grub-2.04/include/grub/ventoy.h`](https://github.com/ventoy/Ventoy/blob/v1.1.18/GRUB2/MOD_SRC/grub-2.04/include/grub/ventoy.h) e [`GRUB2/MOD_SRC/grub-2.04/grub-core/ventoy/ventoy_def.h`](https://github.com/ventoy/Ventoy/blob/v1.1.18/GRUB2/MOD_SRC/grub-2.04/grub-core/ventoy/ventoy_def.h):
* **Classe Abstrata (`ArquivoImagem`):** Representada pelas estruturas de metadados e mapeamento físico de imagens (como `ventoy_iso_file` / `img_info` e `ventoy_img_chunk`), que armazenam o nome, o caminho e a localização física dos setores de cada arquivo no disco.
* **Especializações (`ImagemIso`, `ImagemWim`, `ImagemImg`, `ImagemVhd` e `ImagemEfi`):** Discriminadas pela enumeração `VTOY_FILE_FLT` e pelas constantes `img_type_iso`, `img_type_wim`, `img_type_img`, `img_type_vhd` e `img_type_efi`, permitindo ao **`NucleoVentoy`** despachar cada formato para sua rotina especializada de inicialização.

A modelagem da classe abstrata **`ArquivoImagem`** e de suas especializações no **`NucleoVentoy`** é comprovada diretamente no código-fonte de [`GRUB2/MOD_SRC/grub-2.04/grub-core/ventoy/ventoy_def.h`](https://github.com/ventoy/Ventoy/blob/v1.1.18/GRUB2/MOD_SRC/grub-2.04/grub-core/ventoy/ventoy_def.h) (versão `v1.1.18`):

* **Classe Abstrata `ArquivoImagem`:** Corresponde à estrutura `struct img_info` (e à lista global `g_ventoy_img_list`), que encapsula os metadados genéricos de qualquer mídia detectada — nome (`name`), caminho (`path`), tamanho (`size`) e identificador de formato (`type`).
* **Especializações (`ImagemIso`, `ImagemWim`, `ImagemImg`, `ImagemVhd` e `ImagemEfi`):** Correspondem à enumeração `VTOY_FILE_FLT` e às constantes `img_type_iso`, `img_type_wim`, `img_type_img`, `img_type_vhd` e `img_type_efi`, que discriminam cada formato para despachar o carregamento às rotinas especializadas declaradas no mesmo cabeçalho (`ventoy_cmd_windows_chain_data`, `ventoy_cmd_linux_chain_data`, `ventoy_cmd_wim_chain_data` e `ventoy_cmd_load_vhdboot`).

<img width="707" height="232" alt="image" src="https://github.com/user-attachments/assets/61d14694-5a34-4dcb-bccb-cc26781968a1" />

---

<img width="628" height="395" alt="image" src="https://github.com/user-attachments/assets/f5f6df8f-3ef0-4e15-b129-2ad68e650804" />
<img width="671" height="764" alt="image" src="https://github.com/user-attachments/assets/3efa2cbb-38a5-432b-a5e6-b51799ba9e29" />

---

<img width="433" height="204" alt="image" src="https://github.com/user-attachments/assets/8ca05bcc-5578-41ef-bccb-4c98224d9526" />
<img width="236" height="434" alt="image" src="https://github.com/user-attachments/assets/6055f4fd-7a06-43f1-8e48-fd9d673cf6da" />



 



## 4.3 Diagrama de Pacote
<p align="center">
<img width="600" height="350" alt="diag2-pacotes" src="https://github.com/user-attachments/assets/c74e17d1-faea-49ce-b45d-1a490579d54e" />
<br>
  <strong>Fonte:</strong> Elaborado pelos autores, 2026.
</p>

O diagrama de pacotes representa a organização da estrutura do Ventoy em módulos não dependentes, fazendo uma separação por interfaces de instalações e configuração dos arquivos responsáveis pela inicialização. Para exemplificar, o pacote de Ventoy2Disk_WinUI depende do pacote INSTALL_Playload, que possui arquivos base para tornar o pendrive ou dispositivo inicializável.

Tal dependência também pode ser identificada no código-fonte (**Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.h, na definição de caminhos de arquivos**), na definição demostra que o instalador não gera arquivos de boot do zero, no entanto realiza a busca de binários já prontos dentro da pasta de instalação.  Por exemplo, a utilização de constantes VENTOY_FILE_BOOT_IMG, VENTOY_FILE_CORE_IMG e VENTOY_FILE_DISK_IMG para localizar essas ISOs na base e realizar a gravação na unidade USB.]

**Demonstração da localização no código-fonte utilizando do caminho listado acima para exemplificar :**
<p align="center">
<img width="632" height="176" alt="image" src="https://github.com/user-attachments/assets/27bb3913-218f-41cc-861e-97b1a1e4f882" />
</p>

## 4.4 Diagrama de Atividades
<p align="center">
<img width="550" height="750" alt="diag3-atv" src="https://github.com/user-attachments/assets/d5662b68-3f59-4931-8d98-99b548784b46" />
<br>
  <strong>Fonte:</strong> Elaborado pelos autores, 2026.
</p>

O diagrama representa o fluxo operacional do técnico de suporte desde a inicialização do computador pelo pendrive até o carregamento do instalador do sistema operacional escolhido (Debian ou Windows, no caso da história). O núcleo do Ventoy mapeia a imagem ISO selecionada e aplica as ligações 
necessárias para que o instalador reconheça a mídia virtual para ser instalada em ambiente offline.

Além disso, essa parte pode ser retrata no código-fonte do diretório (**/GRUB2/MOD_SRC/grub-2.04/grub-core/ventoy/ (nos arquivos** ***ventoy_linux.c e ventoy_windows.c***), que demostra o processo de encadeamento da inicialização após a escolha do usuário. A partir dela, o Ventoy verifica o tipo do sistema operaional detectando na ISO para seguir caminhos distintos de execução, preparando as parâmetros de kernel e mosntagem em sistemas Linux (***ventoy_linux.c***) ou para o carregamento específico de sistemas Windows (***ventoy_windows.c***), antes de iniciar o instalador.

<p align="center">
<img width="686" height="760" alt="image" src="https://github.com/user-attachments/assets/d6017957-9754-4fa1-a924-6fdfc0d91e38" />
</p>

<p align="center"> 
<img width="639" height="354" alt="image" src="https://github.com/user-attachments/assets/310c3e21-fb02-4bbb-9ae7-c8ba5ccedb57" />
</p>

## 4.5 Diagrama de sequência

<p align="center">
<img width="1200" height="700" alt="diag5-seq" src="https://github.com/user-attachments/assets/96cf0ff9-3972-487e-8647-ece0eaf8dc58" />
<br>
  <strong>Fonte: </strong> Elaborada pelos autores, 2026.
</p>

O **Diagrama de Sequência UML — Seleção e Boot Offline de ISO (Debian/Windows)** detalha a interação temporal entre o **Técnico de Suporte** e os componentes internos do bootloader do Ventoy desde a inicialização via USB até a transferência de execução para o instalador do sistema operacional em ambiente offline. O fluxo divide-se em três fases sequenciais:

1. **Fase 1 — Inicialização e Varredura das Imagens:** Após o técnico iniciar o equipamento pelo pendrive, o **`NucleoVentoy`** inicializa o bootloader, valida a política de Secure Boot e aciona o componente **`Particao`** para varrer o sistema de arquivos (exFAT/NTFS) e retornar a lista de imagens disponíveis (`Debian.iso`, `Windows.iso`).
2. **Fase 2 — Exibição e Seleção na Interface de Boot:** O núcleo repassa a lista ao **`MenuBoot`**, que renderiza a interface visual no terminal gráfico/texto e aguarda a entrada do técnico. Ao pressionar `ENTER` sobre a ISO desejada, o menu retorna a referência da **`ImagemIso`** selecionada.
3. **Fase 3 — Mapeamento Físico e Carregamento Offline (*Chainload*):** O **`NucleoVentoy`** inicia o encadeamento (`carregarEmCadeia`) e delega à **`ImagemIso`** a leitura dos clusters e setores físicos no disco (`ventoy_img_chunk`). Conforme o firmware ativo (bloco condicional `alt`), o sistema emula a unidade via interrupção BIOS (`emularInt13h`) em modo **Legacy BIOS** ou monta o disco virtual em memória (`montarDiscoRAM`) em modo **UEFI**, transferindo por fim o controle ao instalador offline.

<img width="425" height="776" alt="image" src="https://github.com/user-attachments/assets/70cbefcd-4315-452f-8d0c-d2e00310d83d" />
<img width="626" height="678" alt="image" src="https://github.com/user-attachments/assets/7df307f3-d0cc-44f5-81ba-4c6d7b350056" />
<img width="569" height="170" alt="image" src="https://github.com/user-attachments/assets/61ecd6a3-57e2-448d-b04e-c726d84d160b" />


