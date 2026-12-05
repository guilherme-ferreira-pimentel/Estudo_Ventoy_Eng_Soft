# 5. UML e Compreensão do Sistema

## Diagrama de Contexto 
<p align="center">
<img width="600" height="350" alt="Diagrama de contexto Ventoy-2026-12-05-162409" src="https://github.com/user-attachments/assets/a055101e-7419-4e37-a133-d999f8f254c8" />
<br>
  <strong>Fonte:</strong> Elaborado pelos autores, 2026.
</p>


O diagrama representa a integração entre o sistema Ventoy e o Sistema Operacional instalado na máquina. Nele, o Sistema Operacional é apresentado como um sistema externo que fornece os recursos necessários para a execução do instalador e a preparação do pendrive para utilização do Ventoy.

Essa integração também pode ser identificada no código-fonte (**Ventoy2Disk/Ventoy2Disk/DiskService.c, linhas 46 a 57**), que demonstra que o instalador não realiza diretamente as operações sobre o dispositivo, mas utiliza interfaces nativas disponibilizadas pelo Sistema Operacional. No Windows, por exemplo, é utilizada a função DISK_CleanDisk para receber o identificador da unidade e atribui a limpeza das partições internas do próprio Windowns.

<p align="centro">
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/3ebe4821-3d83-412e-b696-74c420c86421" />
<br>
<strong>Fonte:</strong> Elaborado pelos autores, 2026.

</p>



## Diagrama de Pacote
<p align="center">
<img width="850" height="504" alt="image" src="https://github.com/user-attachments/assets/4a3fee2d-fdda-4a49-b1cd-4bc2b7feb502" />
</p>
