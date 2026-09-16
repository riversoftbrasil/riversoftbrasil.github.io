---
title: Alterar o local da estrutura de pastas do BRADESCO STCP OFTP Client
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

Este procedimento mostra como configurar o **BRADESCO STCP OFTP Client** para utilizar uma pasta diferente ou um compartilhamento de rede como novo local da estrutura de pastas utilizada no envio e recebimento de arquivos.

## Diretório de Dados

O **BRADESCO STCP OFTP Client** utiliza um **Diretório de Dados** para armazenar a estrutura de pastas utilizada no envio e recebimento de arquivos.

Por padrão, esse diretório é criado dentro da pasta em que o **BRADESCO STCP OFTP Client** foi instalado.

Exemplo:

Se o software for instalado em:

```text
C:\STCPCLT_BRADESCO\
```

O **Diretório de Dados** padrão será:

```text
C:\STCPCLT_BRADESCO\DADOS
```

Quando necessário, o **Diretório de Dados** pode ser configurado em outro local, como uma pasta diferente no computador ou um compartilhamento de rede.

Ao alterar esse local, o software passa a procurar as pastas dos perfis no novo caminho configurado. Por esse motivo, a estrutura existente de cada perfil também precisa ser movida para o novo local.

## Estrutura de pastas dos perfis

Dentro do **Diretório de Dados**, cada perfil configurado no software possui sua própria estrutura de pastas.

No exemplo abaixo, `O0055BRADESCO` corresponde ao perfil padrão configurado no **BRADESCO STCP OFTP Client**.

```text
C:\STCPCLT_BRADESCO
└── DADOS
    └── O0055BRADESCO
        ├── CONTROLE
        ├── ENTRADA
        ├── FORMATO
        ├── LOG
        ├── SAIDA
        └── TEMP
```

As principais pastas utilizadas nas transferências são:

- **ENTRADA**: destino dos arquivos recebidos pelo software.
- **SAIDA**: origem dos arquivos que serão enviados pelo software.
- **LOG**: armazena os registros das comunicações e transferências.

## Alterar o Diretório de Dados

Siga as etapas abaixo para configurar um novo local para a estrutura de pastas do **BRADESCO STCP OFTP Client**.

{{< callout type="important" >}}
Dependendo das políticas de segurança do ambiente, pode ser necessário utilizar a opção **Executar como administrador** para abrir o configurador e salvar as alterações corretamente.
{{< /callout >}}

### 1. Acessar o configurador

No computador em que o **BRADESCO STCP OFTP Client** está instalado:

1. Selecione **Iniciar**.
2. Na lista de aplicativos, selecione **BRADESCO STCP OFTP Client**.
3. Selecione **BRADESCO STCP OFTP Client Config**.

<img src="../images/img001.PNG" alt="Configurador STCP" class="doc-image">

{{< callout type="info" >}}
  O atalho para o **BRADESCO STCP OFTP Client Config** também está disponível na pasta **Program**, localizada no diretório de instalação da aplicação.
{{< /callout >}}


### 2. Configurar o novo Diretório de Dados

Na guia **Geral**:

1. Localize o campo **Diretório de dados**.

<img src="../images/img002.PNG" alt="Configurador STCP" class="doc-image">

2. Informe o novo local que será utilizado pelo **BRADESCO STCP OFTP Client**.

O novo local pode ser uma pasta local:

```text
D:\PASTA\DESTINO\
```

Ou um compartilhamento de rede:

```text
\\SERVIDOR\PASTA\DESTINO\
```

3. Selecione **OK** para salvar a configuração.

<img src="../images/img003.PNG" alt="Configurador STCP" class="doc-image">

### 3. Mover a estrutura do perfil

Após configurar o novo **Diretório de Dados**:

1. Abra o **Explorador de Arquivos do Windows**.
2. Acesse a pasta **DADOS** localizada no diretório de instalação padrão do **BRADESCO STCP OFTP Client**.

<img src="../images/img004.PNG" alt="Configurador STCP" class="doc-image doc-image-border">

3. Copie a pasta `O0055BRADESCO` para o novo **Diretório de Dados** configurado no passo anterior.

<img src="../images/img005.PNG" alt="Configurador STCP" class="doc-image doc-image-border">

{{< callout type="important" >}}
**Permissões de acesso:** ao utilizar um compartilhamento de rede, confirme que o usuário responsável pela execução do BRADESCO STCP OFTP Client possui permissão para acessar, ler e gravar no novo local.
{{< /callout >}}

{{< callout type="important" >}}
**Estrutura do perfil:** ao alterar o Diretório de Dados, mova a pasta completa do perfil para o novo local, preservando todas as subpastas existentes.
{{< /callout >}}