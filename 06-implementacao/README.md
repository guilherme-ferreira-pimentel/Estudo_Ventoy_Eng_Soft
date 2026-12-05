# 06 - Implementação Experimental

## 1. Repositório da Intervenção e Fluxo Git
A intervenção prática foi desenvolvida em um fork próprio do projeto **Ventoy** (`v1.1.18`), seguindo o fluxo de versionamento colaborativo exigido:
* **Repositório do código-fonte (Fork):** [pimenteldavinci/Ventoy](https://github.com/pimenteldavinci/Ventoy)
* **Branch de desenvolvimento:** [`feat(ui)`](https://github.com/pimenteldavinci/Ventoy/tree/feat(ui))
* **Pull Request (com descrição e revisão aprovada por `gabriely-prado`):** [Pull Request #1](https://github.com/pimenteldavinci/Ventoy/pull/1) *(ajuste o número `#1` ou `#2` conforme o link final do PR)*
* **Commits principais:**
  * `feat(ui): add tooltips explanatory` (`e2a6664`) — Implementação dos controles estáticos (`?`) e da janela `TOOLTIPS_CLASS` na API Win32.
  * `docs(ui): documenta identificadores dos tooltips no resource.h` (`97ceb23`) — Documentação dos IDs dos novos controles de ajuda.

## 2. Resumo Técnico da Alteração
Foram adicionados ícones de ajuda interativos (`?`) com balões explicativos (*tooltips* nativos Win32 com estilo `TTS_BALLOON`) na janela principal do **Ventoy2Disk** para reduzir dúvidas de usuários iniciantes em operações críticas:
1. **Instalar (`IDC_STATIC_TIP_INSTALL` - ID `1201`):** Alerta que o processo formata o dispositivo USB e apaga todos os dados existentes.
2. **Atualizar (`IDC_STATIC_TIP_UPDATE` - ID `1202`):** Esclarece que a atualização substitui apenas os arquivos internos do Ventoy, preservando as ISOs armazenadas.
3. **Estilo de Partição (`IDC_STATIC_TIP_PARTSTYLE` - ID `1203`):** Explica a diferença entre **MBR** (compatível com BIOS Legacy e UEFI) e **GPT** (recomendado para UEFI moderno e discos acima de 2 TB), indicando o caminho no menu (`Opção > Estilo de Partição`).

### Arquivos Modificados no Código-Fonte
* `Ventoy2Disk/Ventoy2Disk/resource.h`: Definição das constantes dos novos controles estáticos (`1201`, `1202`, `1203`).
* `Ventoy2Disk/Ventoy2Disk/Ventoy2Disk.rc`: Inclusão dos controles `LTEXT "?"` com flag `SS_NOTIFY` (`0x0100`) na dialog `IDD_DIALOG1`.
* `Ventoy2Disk/Ventoy2Disk/WinDialog.c`: Inicialização da janela de tooltip via `CreateWindowEx` (`TOOLTIPS_CLASS`), configuração de largura máxima (`TTM_SETMAXTIPWIDTH`) e registro das estruturas `TOOLINFO` no `WM_INITDIALOG`.

## 3. Evidências de Testes e Execução
A compilação foi validada via MSBuild (`Release | x64`) em ambiente Windows 11, testando o disparo dos balões ao posicionar o cursor (`WM_MOUSEMOVE`) sobre cada ícone `?`:

### Evidência 1 — Tooltip do botão Instalar
<img width="527" height="352" alt="Captura de tela 2026-12-05 041837" src="https://github.com/user-attachments/assets/54ca6690-dea1-4bf3-90e8-1ef3c58a6b00" />


### Evidência 2 — Tooltip do botão Atualizar
<img width="708" height="367" alt="Captura de tela 2026-12-05 041844" src="https://github.com/user-attachments/assets/834048ed-bad8-4088-869b-e1c013e62e71" />


### Evidência 3 — Tooltip do Estilo de Partição (MBR/GPT)
<img width="480" height="358" alt="Captura de tela 2026-12-05 041852" src="https://github.com/user-attachments/assets/6734a957-92a5-45f3-a4c5-5f6f393a4519" />

