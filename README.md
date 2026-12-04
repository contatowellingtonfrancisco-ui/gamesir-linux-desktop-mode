# GameSir Linux Desktop Mode — Nexus 2000

Transforme um controle GameSir em um mouse e teclado auxiliar no desktop Linux. O **Nexus 2000** alterna automaticamente entre o modo desktop e o modo gamepad quando determinados jogos ou launchers são abertos.

> **Status:** configuração real testada em Fedora Linux 45, Hyprland 0.57.2 e Wayland, com GameSir Nova Lite. Projeto comunitário independente, sem vínculo oficial com GameSir, Makima, Valve ou os desenvolvedores dos emuladores.

## Como funciona

O [Makima](https://github.com/cyber-sushi/makima) converte os eventos do controle em ações de mouse e teclado. Um serviço `systemd --user` monitora os processos e controla automaticamente o serviço do Makima:

| Aplicativo detectado | Quando o Nexus 2000 é desativado |
| --- | --- |
| Steam | Enquanto um jogo estiver em execução (processo com `SteamLaunch AppId=`) |
| Heroic Games Launcher | Enquanto o launcher estiver aberto, mesmo na loja ou biblioteca |
| RetroArch | Enquanto o emulador estiver aberto |
| PCSX2 | Enquanto o emulador estiver aberto |

Quando nenhum desses processos está presente, o monitor inicia novamente o `makima.service`. O controle fica disponível para os jogos quando o Makima está parado.

**Importante:** esta é uma lista de processos configurada e testada neste ambiente, não uma detecção universal de qualquer jogo Linux. Outros launchers, emuladores e jogos podem exigir novos critérios.

## Ambiente testado

| Componente | Versão / configuração |
| --- | --- |
| Sistema | Fedora Linux 45 |
| Sessão gráfica | Hyprland 0.57.2 / Wayland |
| Controle | GameSir Nova Lite (identificado como `Zikway HID gamepad`) |
| Mapeamento | Makima |
| Teclado virtual | wvkbd (`deskintl`) |
| Steam | Flatpak (`com.valvesoftware.Steam`) |
| Heroic | Flatpak (`com.heroicgameslauncher.hgl`) |
| RetroArch | Flatpak (`org.libretro.RetroArch`) |
| PCSX2 | Flatpak (`net.pcsx2.PCSX2`) |
| Gerenciamento de serviços | `systemd --user` |

Outras distribuições, ambientes gráficos, controles e métodos de instalação podem exigir adaptações.

## Mapeamento do GameSir Nova Lite

O arquivo de configuração publicado está em [config/Zikway HID gamepad.toml](config/Zikway%20HID%20gamepad.toml).

| Controle | Ação no desktop |
| --- | --- |
| Analógico esquerdo | Mover cursor |
| Analógico direito | Rolagem |
| A | Clique esquerdo |
| B | Clique direito |
| X | Abrir Firefox |
| Y | Alternar teclado virtual wvkbd |
| LT | Abrir Netflix no Firefox |
| RT | Abrir Crunchyroll no Firefox |
| Start | Play/Pause |
| Select | Escape |
| LB / RB | Page Up / Page Down |
| L3 | `Super + F` (alternar tela cheia no Hyprland) |
| R3 | `Super + Q` (fechar janela no Hyprland) |
| Direcional cima / baixo / esquerda / direita | Enviar as teclas G / V / S / D |

Os comandos de Firefox, Netflix e Crunchyroll são exemplos da configuração pessoal usada no teste. Edite o TOML para adaptar os comandos ao seu desktop.

## Instalação

### 1. Compilar o Makima

Consulte também as dependências e instruções oficiais do [Makima](https://github.com/cyber-sushi/makima).

```bash
git clone https://github.com/cyber-sushi/makima.git
cd makima
cargo build --release
```

O executável esperado neste exemplo é:

```text
~/makima/target/release/makima
```

Verifique se o dispositivo virtual de entrada está disponível:

```bash
ls -l /dev/uinput
```

Se o arquivo não existir ou o Makima não tiver permissão para usá-lo, consulte a documentação da sua distribuição. Não altere permissões do sistema às cegas e não execute o Makima como root por padrão.

### 2. Instalar a configuração

```bash
mkdir -p ~/.config/makima
cp "config/Zikway HID gamepad.toml" ~/.config/makima/
```

O dispositivo usado no teste apareceu como `Zikway HID gamepad`. Confirme que seu controle é identificado com esse nome antes de usar o arquivo sem alterações.

### 3. Instalar o teclado virtual (opcional)

O teclado virtual usado nesta configuração é o [wvkbd](https://github.com/jjsullivan5196/wvkbd), compilado com o layout `deskintl`.

Siga as dependências e instruções de compilação do projeto. No ambiente testado, o binário ficou em:

```text
~/wvkbd/wvkbd-deskintl
```

O serviço opcional publicado em [systemd/wvkbd.service](systemd/wvkbd.service) inicia o teclado na sessão do usuário. O botão Y envia o sinal `SIGRTMIN` para alternar sua visibilidade.

O serviço usa `Restart=on-failure` com intervalo de cinco segundos entre tentativas (`RestartSec=5`) e limita a dez tentativas em uma janela de 60 segundos (`StartLimitBurst=10` e `StartLimitIntervalSec=60`). Isso evita ciclos de reinicialização muito rápidos e permite novas tentativas caso o wvkbd falhe durante a inicialização da sessão gráfica. A política melhora a recuperação de falhas, mas não substitui a disponibilidade do display Wayland: se o serviço atingir o limite de tentativas, é necessário limpar o estado de falha e iniciá-lo novamente.

Para verificar o serviço e consultar os registros:

```bash
systemctl --user status wvkbd.service --no-pager
journalctl --user -u wvkbd.service -b --no-pager
```

Se o serviço tiver atingido `start-limit-hit`, depois que a sessão Wayland estiver disponível, recupere-o com:

```bash
systemctl --user reset-failed wvkbd.service
systemctl --user restart wvkbd.service
```

A configuração publicada usa `%h/wvkbd/wvkbd-deskintl` para apontar ao binário no diretório pessoal do usuário. Ajuste o caminho em `ExecStart` se sua instalação estiver em outro local.

### 4. Instalar os serviços do usuário

Os arquivos de serviço estão na pasta [systemd](systemd/). Crie os diretórios:

```bash
mkdir -p ~/.config/systemd/user ~/.local/bin
```

Copie o serviço do Makima, o monitor e o serviço do monitor:

```bash
cp systemd/makima.service ~/.config/systemd/user/
cp scripts/makima-steam-monitor ~/.local/bin/
chmod +x ~/.local/bin/makima-steam-monitor
cp systemd/makima-steam-monitor.service ~/.config/systemd/user/
```

Se for usar o teclado virtual, copie também seu serviço:

```bash
cp systemd/wvkbd.service ~/.config/systemd/user/
```

O serviço do Makima espera o executável em `%h/makima/target/release/makima`. Se você compilou em outro local, ajuste `ExecStart` em `~/.config/systemd/user/makima.service`.

O serviço do wvkbd espera o binário em `%h/wvkbd/wvkbd-deskintl`. Ajuste `ExecStart` se seu caminho for diferente.

Ative os serviços:

```bash
systemctl --user daemon-reload
systemctl --user enable --now makima.service
systemctl --user enable --now makima-steam-monitor.service
```

Para usar o teclado virtual:

```bash
systemctl --user enable --now wvkbd.service
```

### 5. Verificar e testar

Confira os serviços:

```bash
systemctl --user status makima.service makima-steam-monitor.service
```

Consulte o estado do Makima:

```bash
systemctl --user is-active makima.service
```

Teste os comportamentos:

1. Com Steam aberta na biblioteca e sem jogo, o Makima permanece ativo.
2. Ao iniciar um jogo Steam, o Makima é interrompido.
3. Ao fechar o jogo Steam, o Makima volta.
4. Ao abrir a Heroic, o Makima é interrompido, mesmo sem iniciar um jogo.
5. Ao fechar a Heroic, o Makima volta.
6. Ao abrir RetroArch ou PCSX2, o Makima é interrompido.
7. Ao fechar cada emulador, o Makima volta.

O monitor verifica os processos aproximadamente uma vez por segundo. Para acompanhar os registros:

```bash
journalctl --user -u makima.service -f
```

Em outro terminal:

```bash
journalctl --user -u makima-steam-monitor.service -f
```

## Personalização e manutenção

O monitor está em `~/.local/bin/makima-steam-monitor`. Os critérios atuais são:

- Steam: `pgrep -af '[S]teamLaunch AppId='`
- Heroic: `pgrep -x heroic`
- RetroArch: `pgrep -x retroarch`
- PCSX2: `pgrep -x pcsx2-qt`

O monitor interrompe `makima.service` se qualquer critério corresponder; caso contrário, inicia o serviço. Se os nomes dos processos mudarem em outra distribuição ou versão, ajuste e teste os critérios antes de depender deles.

Para parar e desativar a alternância automática:

```bash
systemctl --user disable --now makima-steam-monitor.service
```

Para também parar e desativar o Makima:

```bash
systemctl --user disable --now makima.service
```

Isso não remove os arquivos de configuração nem desinstala os programas.

## Limitações conhecidas

- **Detecção limitada aos processos configurados:** não existe neste projeto uma detecção universal de qualquer jogo. Steam, Heroic, RetroArch e PCSX2 usam critérios específicos descritos acima.
- **Heroic:** a presença do processo `heroic` desativa o Nexus 2000 enquanto o launcher estiver aberto, inclusive na loja ou biblioteca.
- **Steam:** a detecção depende do texto `SteamLaunch AppId=` na linha de comando. Outros métodos de execução podem exigir adaptação.
- **Controle conectado depois do Makima:** no ambiente testado, se o Makima iniciar sem o controle conectado, ele pode não detectar automaticamente uma conexão posterior. Reiniciar `makima.service` pode ser necessário.
- **Identificação do controle:** o TOML usa o nome `Zikway HID gamepad`. Outro modelo ou modo de conexão pode aparecer com nome diferente.
- **Layout do teclado virtual:** `deskintl` é o layout usado no teste; não deve ser confundido com um layout ABNT2 nativo.
- **Atalhos do Hyprland:** L3 e R3 enviam combinações Super+F e Super+Q, que dependem das configurações de atalhos do Hyprland.
- **Permissões:** não execute Makima como root por padrão. Consulte as orientações oficiais do Makima e do Fedora.

## Contribuições

Relatos de testes são bem-vindos. Ao abrir uma issue ou pull request, informe distribuição e versão, ambiente gráfico, sessão (Wayland/X11), modelo do controle e formato de instalação dos aplicativos.

## Licença

A licença deste repositório ainda não foi definida. Até que seja adicionada, não presuma permissão para redistribuir ou reutilizar o conteúdo.
