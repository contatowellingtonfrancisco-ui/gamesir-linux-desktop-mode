# GameSir Linux Desktop Mode

Transforme um controle GameSir em mouse no desktop Linux e pause esse comportamento automaticamente enquanto um jogo da Steam estiver aberto.

> **Status:** documentação baseada em uma configuração real testada em Fedora 45 + Hyprland + Wayland, com GameSir Nova Lite e Steam Flatpak. Projeto comunitário independente, sem vínculo oficial com GameSir, Makima ou Valve.

## Ambiente testado

| Componente | Versão / configuração |
| --- | --- |
| Sistema | Fedora Linux 45 |
| Sessão gráfica | Hyprland 0.57.2 / Wayland |
| Controle | GameSir Nova Lite (identificado pelo Linux como Zikway HID gamepad) |
| Ferramenta de mapeamento | [Makima](https://github.com/cyber-sushi/makima) |
| Steam | Flatpak, pacote `com.valvesoftware.Steam` |
| Inicialização | `systemd --user` |

O foco principal é Fedora + Hyprland. Outras distribuições, ambientes gráficos, controles e instalações da Steam podem exigir adaptações e ainda não são considerados testados.

## Resultado

- Analógico esquerdo move o cursor.
- Analógico direito controla a rolagem.
- Botões executam cliques, atalhos e comandos.
- Makima é interrompido enquanto um jogo Steam está em execução.
- Makima volta a iniciar quando o jogo termina.
- Os serviços iniciam automaticamente na sessão do usuário.

## Como funciona

O Makima lê os eventos do controle e os converte em ações de mouse e teclado. Um serviço auxiliar verifica a cada segundo se existe um processo contendo `SteamLaunch AppId=`:

- Encontrou: para `makima.service`, para que o controle fique disponível ao jogo.
- Não encontrou: inicia `makima.service`, devolvendo o controle ao desktop.

Esse método foi validado com a Steam aberta na biblioteca e durante a execução do jogo Asleep (AppID 1583850), usando Steam Flatpak. A detecção por linha de comando é uma heurística: outros jogos, versões da Steam ou runtimes podem se comportar de forma diferente.

## 1. Instalar e compilar o Makima

Siga também as instruções e dependências oficiais do projeto: [cyber-sushi/makima](https://github.com/cyber-sushi/makima).

No ambiente usado para este tutorial, o código foi compilado localmente:

```bash
git clone https://github.com/cyber-sushi/makima.git
cd makima
cargo build --release
```

O executável resultante fica em:

```text
~/makima/target/release/makima
```

Confirme que o dispositivo virtual de entrada existe:

```bash
ls -l /dev/uinput
```

Se o arquivo não existir ou o Makima não tiver permissão para usá-lo, pare e consulte a documentação da sua distribuição antes de continuar. Não altere permissões do sistema às cegas.

## 2. Instalar a configuração do controle

O exemplo deste repositório está em [config/Zikway HID gamepad.toml](config/Zikway%20HID%20gamepad.toml).

Crie a pasta de configuração e copie o arquivo:

```bash
mkdir -p ~/.config/makima
cp "config/Zikway HID gamepad.toml" ~/.config/makima/
```

Execute o Makima no terminal uma primeira vez para verificar se ele reconhece o controle. O dispositivo usado no teste apareceu como `Zikway HID gamepad`.

### Mapeamento padrão

| Botão / eixo | Ação |
| --- | --- |
| Analógico esquerdo | Cursor |
| Analógico direito | Scroll |
| A | Clique esquerdo |
| B | Clique direito |
| X | Abrir Firefox |
| LT | Abrir Netflix no Firefox |
| RT | Abrir Crunchyroll no Firefox |
| Start | Play/Pause |
| Select | Escape |
| LB / RB | Page Up / Page Down |
| L3 / R3 | Voltar / Avançar |

Os comandos de Firefox, Netflix e Crunchyroll são exemplos pessoais. Edite a seção `[commands]` do TOML se quiser outros aplicativos ou ações.

## 3. Configurar os serviços do usuário

Os arquivos prontos estão na pasta [systemd](systemd/).

Crie as pastas necessárias:

```bash
mkdir -p ~/.config/systemd/user ~/.local/bin
```

Copie o serviço do Makima:

```bash
cp systemd/makima.service ~/.config/systemd/user/
```

O serviço usa `%h/makima/target/release/makima`, que corresponde a `/home/SEU_USUARIO/makima/target/release/makima`. Se você compilou o Makima em outro local, edite `ExecStart` no arquivo `~/.config/systemd/user/makima.service`.

Copie o monitor e seu serviço:

```bash
cp scripts/makima-steam-monitor ~/.local/bin/
chmod +x ~/.local/bin/makima-steam-monitor
cp systemd/makima-steam-monitor.service ~/.config/systemd/user/
```

Ative os serviços:

```bash
systemctl --user daemon-reload
systemctl --user enable --now makima.service
systemctl --user enable --now makima-steam-monitor.service
```

Confira o estado:

```bash
systemctl --user status makima.service
systemctl --user status makima-steam-monitor.service
```

## 4. Testar a alternância com a Steam

1. Deixe a Steam aberta na biblioteca, sem jogo em execução.
2. Confirme que o Makima está ativo e que o controle move o cursor.
3. Inicie um jogo pela Steam.
4. Durante o jogo, o monitor deve parar o Makima.
5. Feche o jogo.
6. O monitor deve iniciar o Makima novamente.

Para observar os registros:

```bash
journalctl --user -u makima.service -f
```

Em outro terminal:

```bash
journalctl --user -u makima-steam-monitor.service -f
```

## 5. Desativar ou remover os serviços

Para parar e desativar a inicialização automática:

```bash
systemctl --user disable --now makima-steam-monitor.service
systemctl --user disable --now makima.service
```

Isso não remove os arquivos de configuração nem desinstala o Makima.

## Limitações conhecidas

- **Controle conectado depois do Makima:** no ambiente testado, se o Makima iniciar sem o controle conectado, ele não detecta automaticamente uma conexão posterior. Foi necessário executar `systemctl --user restart makima.service`. Reconexão automática ainda não está implementada.
- **Detecção de jogos:** o monitor procura o texto `SteamLaunch AppId=` na linha de comando dos processos. É uma solução validada no ambiente descrito, não uma garantia para toda instalação Steam.
- **Controle e identificação:** o arquivo de configuração usa o nome de dispositivo `Zikway HID gamepad`. Outro modelo ou modo de conexão pode aparecer com nome diferente.
- **Permissões:** não execute Makima como root por padrão. Verifique primeiro as permissões e orientações oficiais do Makima e do Fedora.
- **Personalização:** revise os comandos da configuração antes de usar; os exemplos abrem sites no Firefox.

## Contribuições

Relatos de testes são bem-vindos. Ao abrir uma issue ou pull request, informe distribuição e versão, ambiente gráfico, sessão (Wayland/X11), modelo do controle e formato de instalação da Steam.

## Licença

A licença deste repositório ainda não foi definida. Até que seja adicionada, não presuma permissão para redistribuir ou reutilizar o conteúdo.
