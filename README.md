# Grupo5 - construindo uma distribuição GNU/Linux do zero

Trabalho prático da disciplina **CSI204/CSI437 - Sistemas Operacionais (2026-2)**, UFOP - DECSI.
Construímos uma distribuição GNU/Linux mínima, chamada **Grupo5**, seguindo o framework didático
[LecOS](https://github.com/FelpzzzEX/LecOS), e a executamos em uma máquina virtual QEMU.

> Este repositório mostra o que o grupo fez: as capturas de tela de cada etapa e o utilitário
> `fetch`, escrito por nós em Bash. A imagem de disco não está aqui (cerca de 10 GB).

## O que foi feito

| # | Etapa | O que mostra | Print |
|---|-------|--------------|-------|
| 1 | Nome da distribuição | Definimos o nome **Grupo5** e o usamos em todo o sistema | - |
| 2 | GNU GRUB | Bootloader instalado, com a entrada "Grupo5" | [ex02](prints/ex02.png) |
| 3 | Erro de init | Kernel panic: sem PID 1 o kernel não continua o boot | [ex03](prints/ex03.png) |
| 4 | Inicialização via initramfs | Sistema rodando direto na RAM | [ex04](prints/ex04.png) |
| 5 | Volatilidade da RAM | Arquivo criado na RAM some após reiniciar | [ex05a](prints/ex05a.png), [ex05b](prints/ex05b.png) |
| 6 | Persistência em disco | Arquivo gravado no ext4 sobrevive ao reboot (após `sync`) | [ex06a](prints/ex06a.png), [ex06b](prints/ex06b.png) |
| 7 | Identificação do sistema | Prompt `root@Grupo5:/#` (passwd, group, hostname, PS1) | [ex07](prints/ex07.png) |
| 8 | Systemd como PID 1 | `cat /proc/1/comm` retorna `systemd`; estado `degraded` explicado | [ex08](prints/ex08.png) |
| 9 | Utilitário `fetch` | Informações do sistema ao lado de um logo ASCII | [ex09a](prints/ex09a.png), [ex09b](prints/ex09b.png) |

### Aprendizados principais

- **Kernel e init:** o GRUB carrega o kernel, mas só se chega a um shell quando existe um PID 1 executável.
- **RAM x disco:** o mesmo arquivo `/teste.txt` desapareceu quando a raiz estava na RAM (initramfs) e
  permaneceu quando estava no disco ext4, mostrando a diferença entre memória volátil e armazenamento persistente.
- **Estado `degraded`:** o `systemctl --failed` mostrou que só o `systemd-logind.service` falhou
  (D-Bus desabilitado nesta configuração). O sistema segue funcional.

## O `fetch`

Utilitário em **Bash puro**: o sistema não tem `ps`, `grep`, `sed` nem `awk`, então tudo é lido
de `/proc`, `/sys` e `/etc` com recursos internos do shell.

```
        /\            root@Grupo5
       /  \           ===========
      /    \          Distro  | Grupo5
     | /\/\ |         Nucleo  | 6.12.108
     | G  5 |         PID 1   | systemd
     |  \/  |         No ar   | 00:00:59
     |      |         Tarefas | 62
    /|      |\        Memoria | 28 de 90 MiB [##......] 31%
   / |      | \       Raiz /  | 356M de 9.8G (4%)
  /__|______|__\
```

### Uso

```
fetch [-l NOME] [-L] [-h]
  -l NOME   usa o logo NOME (prevalece sobre o fetch.conf)
  -L        lista os logos instalados
  -h        mostra a ajuda
```

### De onde vem cada informação

| Informação | Fonte |
|------------|-------|
| usuário@máquina | `id -un` e `/etc/hostname` |
| Distro | campo `PRETTY_NAME` de `/etc/os-release` |
| Núcleo | `/proc/sys/kernel/osrelease` |
| PID 1 | `/proc/1/comm` |
| No ar | 1º campo de `/proc/uptime` |
| Tarefas | diretórios numéricos de `/proc` |
| Memória | `MemTotal` e `MemAvailable` de `/proc/meminfo` |
| Raiz / | `df -h /` |

### Decisões de projeto

- O `/etc/fetch.conf` é **lido, nunca executado** (sem `source`), para não rodar comandos arbitrários.
- Prioridade do logo: `-l` > `fetch.conf` > logo padrão. Sem o arquivo de configuração o programa continua funcionando.
- Nomes com `/` ou `..` são recusados (código de saída 3), o que impede sair de `/usr/share/fetch/logos`.
  Logo inexistente retorna 4; opção inválida retorna 2.
- Alinhamento com `printf '%-*s'`, medindo a largura do maior logo; saída sempre abaixo de 80 colunas.

### Instalação no sistema Grupo5 (segue o FHS)

```
fetch/fetch        ->  /usr/bin/fetch          (chmod +x)
fetch/fetch.conf   ->  /etc/fetch.conf
fetch/logos/*.txt  ->  /usr/share/fetch/logos/
```

Para testar em qualquer Linux sem instalar, ajuste `DIR_LOGOS` e `CONF` no início do script.

## Estrutura do repositório

```
.
├── fetch/
│   ├── fetch          # script Bash
│   ├── fetch.conf     # LOGO=foguete
│   └── logos/         # foguete.txt, pinheiro.txt
├── prints/            # capturas do QEMU de cada exercício
└── README.md
```

## Créditos

- Framework e tutorial: [LecOS](https://github.com/FelpzzzEX/LecOS), de FelpzzzEX.
- Disciplina: CSI204/CSI437 - Sistemas Operacionais, Prof. Samuel Souza Brito, UFOP.
- O código do `fetch` e os logos são de autoria do grupo.

## Integrantes

Luan Henrique Pais, Arthur Augusto, Weder Araujo de Souza e Brenda Mel Rocha de Oliveira.
