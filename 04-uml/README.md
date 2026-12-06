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

O diagrama de classes modela a arquitetura do Ventoy adaptando seus módulos e estruturas em C para a orientação a objetos. Nesse modelo, a interface de instalação ***InterfaceInstalador*** é separado pelo boot ***NúcleoVentoy***, que gerencia a classe abstrata ***ArquivoImagem*** e suas especializações(ImagemIso, ImagemWim, ImagemImg, ImagemVhd e ImagemEfi) para carregar diferentes tipos de imagens, como comprovado no README do software.

Ao partir para o código é possível notar essa relação entre o núcleo de boot e as imagens através do (**GRUB2/MOD_SRC/grub-2.04/include/grub/ventoy.h**), onde são definidas as estruturas(***structs***) de armazenamento de imagem. Por exemplos, a ***struct*** ventoy_iso_file, guarda nome, o caminho e a posição físicas dos setores ***ventoy_img_chunk*** de cada arquivo da classe ***ArquivoImagem***.

A classe InterfaceInstalador é comprovada no código-fonte de Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.c: as funções Ventoy2DiskInit e FilterPhysicalDrive implementam a listagem de unidades USB (+listarUnidades()), enquanto IsVentoyPhyDrive e GetVentoyFsNameInPhyDrive validam o estilo de particionamento (MBR ou GPT via assinatura "EFI PART" / flag 0xEE) e o sistema de arquivos (exFAT, NTFS, FAT32), evidenciando que o módulo atua exclusivamente no provisionamento e diagnóstico do dispositivo físico no sistema hospedeiro, separado do motor de boot (NucleoVentoy).

<img width="707" height="232" alt="image" src="https://github.com/user-attachments/assets/61d14694-5a34-4dcb-bccb-cc26781968a1" />

---

<img width="628" height="395" alt="image" src="https://github.com/user-attachments/assets/f5f6df8f-3ef0-4e15-b129-2ad68e650804" />
<img width="671" height="764" alt="image" src="https://github.com/user-attachments/assets/3efa2cbb-38a5-432b-a5e6-b51799ba9e29" />

---

<img width="472" height="246" alt="image" src="https://github.com/user-attachments/assets/8938e53d-f42f-4160-95c9-ad9ade066ad2" />
<img width="251" height="438" alt="image" src="https://github.com/user-attachments/assets/4b0c26f0-b84a-46ee-870e-30b07f373a59" />


 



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



