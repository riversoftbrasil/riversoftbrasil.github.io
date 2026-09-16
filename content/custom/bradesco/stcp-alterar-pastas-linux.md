---
title: Alterar o local da estrutura de pastas do BRADESCO STCP Gemini Client
sidebar:
    exclude: true
toc: false
excludeSearch: true
breadcrumbs: false
cascade:
    type: default
hideHamburger: true
---
## Visão geral

Este procedimento mostra como configurar o **BRADESCO STCP Gemini Client** no Linux para utilizar um diretório diferente como novo local da estrutura de pastas utilizada no envio e recebimento de arquivos.

## Diretório de Dados

O **BRADESCO STCP Gemini Client** utiliza um **Diretório de Dados** para armazenar a estrutura de pastas utilizada no envio e recebimento de arquivos.

Por padrão, o software é instalado no diretório:

```text
/usr/local/stcpclient
```

E o **Diretório de Dados** padrão é:

```text
/usr/local/stcpclient/data
```

No Linux, o local utilizado como **Diretório de Dados** é definido pelo parâmetro `DataDirectory`, localizado no arquivo de configuração da instância:

```text
/usr/local/stcpclient/configs/INSTANCE-STCPClt.json
```

Quando necessário, esse parâmetro pode ser alterado para que o software utilize outro diretório.

Após a alteração, ao executar novamente o **BRADESCO STCP Gemini Client**, a estrutura de diretórios necessária é criada automaticamente no novo local configurado.

## Estrutura de pastas

Dentro do **Diretório de Dados**, cada perfil configurado no software possui sua própria estrutura de pastas.

No exemplo abaixo, `O0055BRADESCO` corresponde ao perfil padrão configurado no **BRADESCO STCP OFTP Client**.

Exemplo:

```text
/usr/local/stcpclient/data/STCPClt/O0055BRADESCO
├── CONTROLE
├── ENTRADA
├── FORMATOS
├── SAIDA
└── TEMP
```

As principais pastas utilizadas nas transferências são:

* **ENTRADA**: destino dos arquivos recebidos pelo software.
* **SAIDA**: origem dos arquivos que serão enviados pelo software.

## Alterar o Diretório de Dados

Siga as etapas abaixo para configurar um novo local para a estrutura de pastas do **BRADESCO STCP Gemini Client**.

{{< callout type="important" >}}
O usuário utilizado para realizar a alteração precisa possuir permissão para editar o arquivo de configuração da instância. Pode ser necessário utilizar `sudo`.
{{< /callout >}}

### 1. Acessar o arquivo de configuração

No servidor em que o **BRADESCO STCP Gemini Client** está instalado, acesse o terminal.

Edite o arquivo de configuração da instância:

```bash
vi /usr/local/stcpclient/configs/INSTANCE-STCPClt.json
```

Caso seja necessário utilizar privilégios administrativos:

```bash
sudo vi /usr/local/stcpclient/configs/INSTANCE-STCPClt.json
```

### 2. Localizar o parâmetro DataDirectory

No arquivo `INSTANCE-STCPClt.json`, localize a seção `Startup`.

A configuração padrão contém o parâmetro:

```json
"Startup": {
    "OSType": "LINUX",
    "ServiceName": "STCPClt",
    "ServiceDescription": "Instancia padrao",
    "Version": "",
    "DataDirectory": "/usr/local/stcpclient/data",
    "MaxSessions": 1,
    "IntervalSchedule": 60000,
    "SerialNumber": "F1513B30B4D34A4199CDD1CD28549EDBA314",
    "DisableSchedule": 1,
    "ExternalLockEnable": 1,
    "ExternalLockTimeout": 15000,
    "ExternalLockWait": 15,
    "ExternalLockRetries": 1,
    "MaximunConsoleMsgs": 100,
    "MaximunAsyncProcesses": 1024,
    "TempDirectoryName": "TEMP",
    "ControlDirectoryName": "CONTROLE",
    "FormatDirectoryName": "FORMATOS",
    "InboxDirectoryName": "ENTRADA",
    "RestartDirectoryName": "RESTART",
    "OutboxDirectoryName": "SAIDA",
    "PendingDirectoryName": "PENDENTES",
    "BackupDirectoryName": "BACKUP"
}
```

O parâmetro responsável pelo local da estrutura de diretórios é:

```text
"DataDirectory": "/usr/local/stcpclient/data"
```

### 3. Configurar o novo Diretório de Dados

Altere o valor de `DataDirectory` para o novo local que será utilizado pelo **BRADESCO STCP Gemini Client**.

Por exemplo:

```text
"DataDirectory": "/pasta/destino"
```

Salve o arquivo após realizar a alteração.

{{< callout type="important" >}}
Mantenha a estrutura JSON válida durante a alteração.
Não remova aspas, vírgulas ou outros elementos do arquivo de configuração.
{{< /callout >}}

### 4. Executar novamente a aplicação

Após salvar a configuração, execute novamente o **BRADESCO STCP Gemini Client**.

Por exemplo:

```text
stcpclient -p O0055BRADESCO -r 1 \
    /usr/local/stcpclient/configs/stcpclient.config.json
```

Ao iniciar, a aplicação passa a utilizar o caminho definido em `DataDirectory` e cria automaticamente a estrutura de diretórios necessária no novo local.

Por exemplo, utilizando:

```text
"DataDirectory": "/pasta/destino"
```

A estrutura será criada a partir de:

```text
/pasta/destino/
```

Com as pastas definidas na configuração da instância, como:

```text
/pasta/destino/STCPClt/O0055BRADESCO
├── CONTROLE
├── ENTRADA
├── FORMATOS
├── SAIDA
└── TEMP
```

{{< callout type="important" >}}
**Permissões de acesso:** confirme que o usuário responsável pela execução do **BRADESCO STCP Gemini Client** possui permissão de leitura e gravação no novo Diretório de Dados.
{{< /callout >}}

