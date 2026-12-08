---
# title: STCP Gemini Client
sidebar:
    hide: true
    exclude: true
toc: true
excludeSearch: true
breadcrumbs: false
cascade:
  type: docs
hideHamburger: true
---
<br/>
<div style="font-size: 0.875rem; font-weight: 600; letter-spacing: 0.08em; color: #6b7280;">
  STCP GEMINI CLIENT
</div>

<h1 style="margin-top: 0.25rem;">
  Guia de configuração e operação
</h1>

## Objetivo

Este guia apresenta os comandos e procedimentos utilizados na configuração e operação do STCP Gemini Client em ambiente Linux, abrangendo a administração de instâncias, perfis e tipos de arquivo, a transferência de arquivos via OFTP e a consulta dos logs da aplicação.

## Comandos disponíveis

| Comando | Descrição |
| --- | --- |
| `stcpclient` | Executa a comunicação e a transferência de arquivos. |
| `stcpclient-config` | Cria, consulta e altera os arquivos de configuração. |

## Arquivos de configuração

Por padrão, os arquivos de configuração estão localizados em `/usr/local/stcpclient/configs`.

| Arquivo | Descrição |
| --- | --- |
| `stcpclient.config.json` | Configuração geral da aplicação. |
| `INSTANCE-STCPClt.json` | Configuração da instância. |
| `PROFILE-STCPClt-<PROFILE>.json` | Configuração do perfil. |
| `FTYPE-STCPClt-<PROFILE>-<FTYPE>.json` | Configuração do tipo de arquivo. |

O parâmetro `DBName`, presente no arquivo `stcpclient.config.json`, define o diretório de armazenamento dos arquivos INSTANCE, PROFILE e FTYPE.

## Configurador (stcpclient-config)

O configurador disponibiliza os seguintes comandos:

| Comando | Descrição |
| --- | --- |
| `init` | Inicializa a configuração do ambiente. |
| `variables` | Consulta os principais parâmetros configurados. |
| `newprofile` | Cria um perfil. |
| `newftype` | Cria um tipo de arquivo. |
| `editinstance` | Altera os parâmetros da instância. |
| `editprofile` | Altera os parâmetros de um perfil. |
| `editftype` | Altera os parâmetros de um tipo de arquivo. |

### Inicialização (init)

Para realizar a configuração inicial, execute:

```bash
stcpclient-config init
```

O comando inicia um processo interativo para criação da instância, do primeiro perfil e do tipo de arquivo `DEFAULT`.

Durante a configuração, são solicitados o número de série, o sistema operacional, o nome do perfil, o Odette ID, a senha, o endereço remoto, a porta de comunicação e as opções de TLS, backup e nome longo.

{{< callout type="info" >}}
Caso a instância já esteja configurada, utilize `newprofile` ou `newftype` para adicionar novos perfis ou tipos de arquivo.
{{< /callout >}}

### Consulta de parâmetros (variables)

Para consultar os principais parâmetros de um perfil, execute:

```bash
stcpclient-config variables --profile CLIENTE
```

| Parâmetro | Descrição |
| --- | --- |
| `Idcode` | Odette ID. |
| `ipRemote` | Endereço remoto. |
| `portIp` | Porta de comunicação. |
| `Backup` | `0` — desabilitado; `1` — habilitado. |
| `longName` | `26` — desabilitado; `128` — habilitado. |
| `SerialNumber` | Número de série. |

### Criação de perfil (newprofile)

```bash
stcpclient-config newprofile
```

O comando solicita interativamente os parâmetros do novo perfil, de forma semelhante ao comando `init`, sem solicitar o número de série.

### Criação de tipo de arquivo (newftype)

```bash
stcpclient-config newftype
```

Informe o perfil, o nome do tipo de arquivo e a classe desejada (Default ou Regex). Para a classe Regex, informe também a expressão regular.

{{< callout type="warning" >}}
Caso o nome informado já exista, o configurador informa que os parâmetros do tipo de arquivo existente poderão ser modificados ao continuar a operação. Não renomeie o tipo de arquivo `DEFAULT` criado com o perfil.
{{< /callout >}}

### Alteração da instância (editinstance)

Para consultar as opções disponíveis, execute:

```bash
stcpclient-config editinstance --help
```

| Opção | Abreviação | Descrição |
| --- | --- | --- |
| `--serialnumber` | `-s` | Altera o número de série. |
| `--newpath` | `-n` | Define temporariamente um arquivo de configuração alternativo. |
| `--help` | `-h` | Exibe a ajuda. |

**Alteração do número de série**

```bash
stcpclient-config editinstance --serialnumber "<SERIAL>"
```

### Alteração de perfil (editprofile)

Para consultar as opções disponíveis, execute:

```bash
stcpclient-config editprofile --help
```

| Opção | Abreviação | Descrição |
| --- | --- | --- |
| `--profile` | `-p` | Identifica o perfil. |
| `--idcode` | `-i` | Altera o Odette ID. |
| `--password` | `-c` | Altera a senha do Odette ID. |
| `--ipremote` | `-r` | Altera o endereço remoto. |
| `--ipport` | `-t` | Altera a porta de comunicação. |
| `--backup` | `-b` | Habilita ou desabilita o backup (`true` ou `false`). |
| `--longname` | `-o` | Habilita ou desabilita o nome longo (`true` ou `false`). |
| `--cryptpwd` | `-s` | Define temporariamente uma palavra criptográfica alternativa. |
| `--newpath` | `-n` | Define temporariamente um arquivo de configuração alternativo. |
| `--help` | `-h` | Exibe a ajuda. |

O parâmetro `--profile` (`-p`) é obrigatório nas operações de alteração.

**Alteração do Odette ID**

```bash
stcpclient-config editprofile -p CLIENTE --idcode USUARIO01
```

**Alteração da senha**

```bash
stcpclient-config editprofile -p CLIENTE --password '<SENHA>'
```

**Alteração do endereço remoto**

```bash
stcpclient-config editprofile -p CLIENTE --ipremote 192.0.2.10
```

**Alteração da porta de comunicação**

```bash
stcpclient-config editprofile -p CLIENTE --ipport 3305
```

**Habilitação e desabilitação de backup**

```bash
stcpclient-config editprofile -p CLIENTE --backup true
stcpclient-config editprofile -p CLIENTE --backup false
```

**Habilitação e desabilitação de nome longo**

```bash
stcpclient-config editprofile -p CLIENTE --longname true
stcpclient-config editprofile -p CLIENTE --longname false
```

**Alteração da senha com palavra criptográfica alternativa**

```bash
stcpclient-config editprofile -p CLIENTE --password '<SENHA>' --cryptpwd '<PALAVRA_CRIPTOGRAFICA>'
```

O parâmetro `--cryptpwd` substitui a palavra criptográfica do arquivo de configuração apenas durante a execução do comando.

{{< callout type="warning" >}}
Senhas e palavras criptográficas informadas na linha de comando podem ficar expostas no histórico do shell ou na listagem de processos. Substitua os valores ilustrativos pelos valores do ambiente e não registre credenciais em documentação ou logs.
{{< /callout >}}

### Alteração de tipo de arquivo (editftype)

Para consultar as opções disponíveis, execute:

```bash
stcpclient-config editftype --help
```

| Opção | Abreviação | Descrição |
| --- | --- | --- |
| `--profile` | `-p` | Identifica o perfil. |
| `--filename` | `-f` | Identifica o tipo de arquivo. |
| `--copyftype` | `-c` | Copia as configurações para um novo tipo de arquivo. |
| `--rename` | `-r` | Renomeia o tipo de arquivo. |
| `--regex` | `-x` | Define uma expressão regular. |
| `--default` | `-d` | Remove a validação por expressão regular. |
| `--newpath` | `-n` | Define temporariamente um arquivo de configuração alternativo. |
| `--help` | `-h` | Exibe a ajuda. |

Os parâmetros `-p` e `-f` são obrigatórios nas operações de alteração.

**Cópia de um tipo de arquivo**

```bash
stcpclient-config editftype -p CLIENTE -f DEFAULT --copyftype DOCUMENTOS
```

**Alteração do nome de um tipo de arquivo**

Considerando um tipo de arquivo da classe Regex previamente criado com o nome `PDF`:

```bash
stcpclient-config editftype -p CLIENTE -f PDF --rename DOCUMENTOS_PDF
```

**Alteração da expressão regular**

```bash
stcpclient-config editftype -p CLIENTE -f DOCUMENTOS_PDF --regex '(?i).*\.pdf'
```

**Remoção da expressão regular**

```bash
stcpclient-config editftype -p CLIENTE -f DOCUMENTOS_PDF --default
```

{{< callout type="info" >}}
O manual informa que tipos da classe Default não podem ser renomeados nem receber uma expressão regular diretamente. Não utilize `--copyftype` com `--rename`, nem `--default` com `--regex` na mesma execução.
{{< /callout >}}

### Arquivo de configuração alternativo

Quando o arquivo de configuração não estiver no diretório padrão, utilize `--newpath` para indicar sua localização.

```bash
stcpclient-config init --newpath /opt/client/stcpclient.config.json
```

```bash
stcpclient-config variables --profile CLIENTE --newpath /opt/client/stcpclient.config.json
```

```bash
stcpclient-config editprofile -p CLIENTE --ipport 3305 --newpath /opt/client/stcpclient.config.json
```

A opção é válida apenas durante a execução do comando e deverá ser informada novamente nas operações subsequentes que utilizarem o arquivo alternativo.

### Idioma do configurador

O parâmetro `ApplMsgLanguage`, presente em `stcpclient.config.json`, define o idioma das mensagens do configurador.

| Valor | Idioma |
| --- | --- |
| `ptb` | Português. |
| `enu` | Inglês. |
| `esp` | Espanhol. |

Na ausência desse parâmetro, o configurador utiliza o idioma do sistema operacional.

## Execução do Client (stcpclient)

O comando `stcpclient` estabelece a comunicação com o servidor remoto utilizando o perfil informado.

```bash
stcpclient <CONFIG> -p <PROFILE> -m <MODO> -r <TENTATIVAS> -t <ESPERA>
```

| Opção | Descrição |
| --- | --- |
| `<CONFIG>` | Caminho do arquivo de configuração geral. |
| `-p` | Nome do perfil. |
| `-m` | Modo de transferência. |
| `-r` | Número de tentativas de reconexão em caso de erro. |
| `-t` | Tempo de espera entre tentativas de reconexão. |

### Modos de transferência

| Modo | Descrição |
| --- | --- |
| `S` | Envio de arquivos (Send). |
| `R` | Recebimento de arquivos (Receive). |
| `B` | Envio e recebimento de arquivos (Both). |

{{< callout type="info" >}}
Após a configuração inicial, realize pelo menos uma conexão sem arquivos pendentes para envio antes de iniciar as transferências. Caso existam arquivos disponíveis no servidor remoto, eles poderão ser recebidos conforme o modo de transferência utilizado.
{{< /callout >}}

### Envio de arquivos

```bash
stcpclient /usr/local/stcpclient/configs/stcpclient.config.json -p CLIENTE -m S -r 1 -t 1
```

### Recebimento de arquivos

```bash
stcpclient /usr/local/stcpclient/configs/stcpclient.config.json -p CLIENTE -m R -r 1 -t 1
```

### Envio e recebimento de arquivos

```bash
stcpclient /usr/local/stcpclient/configs/stcpclient.config.json -p CLIENTE -m B -r 1 -t 1
```

## Diretórios de transferência

Após a primeira conexão, verifique a estrutura de diretórios do perfil em `/usr/local/stcpclient/data/STCPClt/CLIENTE`.

```text
CLIENTE/
├── CONTROLE/
├── ENTRADA/
├── FORMATOS/
├── SAIDA/
│   ├── BACKUP/
│   └── PENDENTES/
└── TEMP/
```

Os arquivos a serem enviados devem ser disponibilizados em `SAIDA`. Os arquivos recebidos são armazenados em `ENTRADA`. Quando o backup estiver habilitado, os arquivos transmitidos são armazenados em `SAIDA/BACKUP`.

Quando necessário, ajuste o proprietário e as permissões dos arquivos de acordo com o usuário utilizado pela aplicação.

## Verificação dos logs

Todo o processo de comunicação e transferência de arquivos do STCP Gemini Client é registrado em arquivos de log, permitindo identificar eventos de conexão, envio e recepção de arquivos, assim como eventuais falhas.

### Localização dos arquivos de log

Por padrão, os arquivos de log são gerados diariamente no diretório:

```text
/usr/local/stcpclient/logs
```

| Arquivo | Descrição |
| --- | --- |
| `stcplogmsgs-AAAAMMDD.txt` | Mensagens e eventos da aplicação. |
| `stcplogtransfers-AAAAMMDD.txt` | Registros de transferências de arquivos. |

### Principais eventos

| Código | Descrição |
| --- | --- |
| `MSG0044` | Início da instância |
| `MSG0055` | Início de conexão de saída |
| `MSG0031` | Fim de transmissão com sucesso |
| `MSG0035` | Início de recepção |
| `MSG0039` | Fim de recepção com sucesso |
| `MSG0159` | Recepção confirmada (EERP) com sucesso |
| `MSG0065` | Fim de conexão de saída |
| `MSG0043` | Fim da instância |

### Validação da comunicação e transferência

Através dos arquivos de log é possível verificar:

- O estabelecimento e encerramento das conexões.
- O sucesso ou falha na autenticação.
- O sucesso ou falha no envio e recepção de arquivos.
- As confirmações de entrega (EERP).

{{< callout type="info" >}}
O indicador `OUT` presente nos logs identifica o sentido da conexão, independentemente do sentido da transferência de arquivos. Uma conexão de saída pode realizar tanto o envio quanto a recepção de arquivos.
{{< /callout >}}
