# GameSir Linux Desktop Mode

Use um controle GameSir como mouse no desktop Linux e devolva o controle aos jogos da Steam automaticamente.

> **Status:** configuração funcional testada em um ambiente específico. Este projeto é uma documentação comunitária independente, não oficial da GameSir, do Makima ou da Valve.

## O que este projeto faz

- Usa o analógico esquerdo para mover o cursor.
- Usa o analógico direito para rolar páginas.
- Mapeia botões para cliques, atalhos e abertura de aplicativos.
- Interrompe o Makima enquanto um jogo da Steam está em execução.
- Reativa o Makima quando o jogo termina.
- Inicia os serviços automaticamente na sessão do usuário.

## Ambiente em que foi testado

| Componente | Ambiente |
| --- | --- |
| Distribuição | Fedora Linux 45 |
| Sessão gráfica | Hyprland / Wayland |
| Controle | GameSir Nova Lite |
| Mapeamento | [Makima](https://github.com/cyber-sushi/makima) |
| Steam | Flatpak |
| Gerenciamento de serviços | systemd --user |

Outras distribuições, controles e formas de instalação da Steam podem exigir adaptações. Não presuma compatibilidade sem testar.

## Como funciona

O Makima recebe os eventos do controle e os transforma em ações de mouse e teclado. Um segundo serviço verifica a cada segundo se existe um processo com o argumento `SteamLaunch AppId=`:

- Se encontrar esse argumento, interrompe `makima.service`, liberando o controle para o jogo.
- Se não encontrar, inicia `makima.service`, devolvendo o controle ao desktop.

O padrão foi observado durante testes com a Steam aberta na biblioteca e com o jogo Asleep. A detecção por linha de comando é uma solução prática, mas pode variar conforme a versão da Steam, o runtime e o modo como um jogo é iniciado.

## Mapeamento de exemplo

Este é o mapeamento usado no ambiente de teste. Os comandos de Netflix e Crunchyroll são apenas exemplos e podem ser substituídos.

| Controle | Ação |
| --- | --- |
| Analógico esquerdo | Cursor do mouse |
| Analógico direito | Scroll |
| A | Clique esquerdo |
| B | Clique direito |
| X | Abrir Firefox |
| LT | Abrir Netflix no Firefox |
| RT | Abrir Crunchyroll no Firefox |
| Start | Play/Pause |
| Select | Escape |
| LB | Page Up |
| RB | Page Down |
| L3 | Voltar |
| R3 | Avançar |

## Arquivos do systemd

### Makima

Crie `~/.config/systemd/user/makima.service`:

```ini
[Unit]
Description=Makima Gamepad Mouse Controller
After=graphical-session.target

[Service]
Type=simple
ExecStart=/home/SEU_USUARIO/makima/target/release/makima
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

Substitua `/home/SEU_USUARIO/makima/target/release/makima` pelo caminho real do executável Makima no seu computador.

### Monitor da Steam

Crie `~/.local/bin/makima-steam-monitor`:

```bash
#!/usr/bin/bash

MAKIMA_SERVICE="makima.service"

while true; do
    if pgrep -af '[S]teamLaunch AppId=' >/dev/null; then
        systemctl --user stop "$MAKIMA_SERVICE"
    else
        systemctl --user start "$MAKIMA_SERVICE"
    fi

    sleep 1
done
```

Dê permissão de execução:

```bash
chmod +x ~/.local/bin/makima-steam-monitor
```

Crie `~/.config/systemd/user/makima-steam-monitor.service`:

```ini
[Unit]
Description=Makima Steam Game Monitor
After=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/makima-steam-monitor
Restart=always
RestartSec=2

[Install]
WantedBy=default.target
```

Recarregue e ative os serviços:

```bash
systemctl --user daemon-reload
systemctl --user enable --now makima.service
systemctl --user enable --now makima-steam-monitor.service
```

Verifique o monitor:

```bash
systemctl --user status makima-steam-monitor.service
```

## Observações importantes

- O caminho do executável Makima precisa ser ajustado para cada usuário.
- O exemplo pressupõe que `pgrep` esteja instalado e que os processos do runtime Steam sejam visíveis na sessão do usuário.
- O monitor pode iniciar o Makima mesmo que o controle esteja desconectado. A reconexão automática do controle não foi validada neste tutorial.
- Se você usa Steam de outra forma que não Flatpak, valide a detecção antes de depender dela.
- Faça backup dos seus arquivos antes de substituir configurações existentes.
- Para interromper o monitor: `systemctl --user disable --now makima-steam-monitor.service`.

## Contribuições

Relatos de testes em outras distribuições, controles e versões da Steam são bem-vindos. Ao contribuir, informe seu sistema, tipo de sessão gráfica, modelo do controle e forma de instalação da Steam.

## Licença

A licença ainda será definida. Até lá, consulte o mantenedor antes de redistribuir ou incorporar o conteúdo deste repositório em outros projetos.
