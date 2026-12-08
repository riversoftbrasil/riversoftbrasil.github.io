---
title: "Instalação"
weight: 10
toc: true
layout: docs
next: /stcp-gemini/install/rename/config/
prev: /stcp-gemini/install/rename/
---
## Instalação do STCP Directlink

Antes de iniciar a instalação, certifique-se de que os requisitos da plataforma foram atendidos e que o repositório Riversoft está corretamente configurado no servidor.

Após concluir essas etapas, instale o pacote do STCP Directlink utilizando o comando abaixo:

```shell
dnf install -y stcpdirectlink
```

Durante a instalação, o gerenciador de pacotes irá resolver e instalar automaticamente as dependências necessárias disponíveis nos repositórios configurados no sistema.

{{< callout type="info" >}}
Se o repositório Riversoft ainda não estiver configurado, consulte **[Configuração do repositório Riversoft](/stcp-gemini/install/getting-started/repo/)** antes de continuar.
{{< /callout >}}

Após a conclusão, confirme se o pacote foi instalado corretamente:

```shell
rpm -q stcpdirectlink
```

Se a instalação tiver sido concluída com sucesso, o comando exibirá a versão do pacote instalado.

{{< callout type="info" >}}
A instalação do pacote disponibiliza os arquivos e componentes necessários ao STCP Directlink. As definições específicas do ambiente são realizadas posteriormente durante a etapa de configuração.
{{< /callout >}}

Por padrão, os arquivos do STCP Directlink são instalados no diretório:

```text
/usr/local/stcpdirectlink
```

## Próxima etapa

Após validar a instalação, prossiga para **[Configuração inicial do STCP Directlink](/stcp-gemini/install/directlink/config/)**.