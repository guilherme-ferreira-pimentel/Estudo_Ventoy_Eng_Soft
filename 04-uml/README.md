# 5. UML e Compreensão do Sistema

## Diagrama de Contexto 
<p align="center">
<img width="600" height="350" alt="Diagrama de contexto Ventoy-2026-12-05-162409" src="https://github.com/user-attachments/assets/a055101e-7419-4e37-a133-d999f8f254c8" />
</p>

O diagrama representa a integração entre o sistema Ventoy e o Sistema Operacional instalado na máquina. Nele, o Sistema Operacional é apresentado como um sistema externo que fornece os recursos necessários para a execução do instalador e a preparação do pendrive para utilização do Ventoy.

Essa interação também pode ser identificada no código-fonte, que demonstra que o instalador não realiza diretamente as operações sobre o dispositivo, mas utiliza interfaces nativas disponibilizadas pelo Sistema Operacional. No Windows, por exemplo, é utilizada a função DeviceIoControl, que permite executar operações de controle sobre o dispositivo, incluindo procedimentos relacionados à limpeza e ao particionamento do pendrive


## Diagrama de Pacote
<p align="center">
<img width="850" height="504" alt="image" src="https://github.com/user-attachments/assets/4a3fee2d-fdda-4a49-b1cd-4bc2b7feb502" />
</p>
