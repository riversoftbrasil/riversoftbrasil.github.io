---
title: "Automatizar o recebimento no Linux"
weight: 30
---

O **STCP Gemini Client** pode ser utilizado em processos automatizados no Linux.

Essa abordagem é indicada quando o recebimento precisa ocorrer sem intervenção manual, por exemplo através de um agendamento do sistema.

## Conceito

O STCP Gemini Client é executado por linha de comando. Dessa forma, a execução pode ser chamada por um `cron` ou por outro mecanismo de automação do ambiente.

{{< callout type="info" >}}
O agendamento automatiza a execução do cliente STCP. Ele não transforma a comunicação Pluxee em uma API e não altera o processo de geração dos arquivos do lado Pluxee.
{{< /callout >}}

## Antes de automatizar

{{% steps %}}

### 1. Conclua a instalação e configuração

Garanta que o STCP Gemini Client já esteja instalado e que a caixa postal esteja configurada.

### 2. Teste a execução manual

Execute o processo manualmente e confirme que a conexão e o recebimento funcionam corretamente.

### 3. Defina a periodicidade

Determine com que frequência o ambiente precisa consultar a caixa postal.

### 4. Configure o agendamento

Adicione o comando utilizado na execução do STCP ao `crontab` do usuário responsável pelo processo.

### 5. Preserve os logs

Garanta que os logs da execução sejam mantidos para diagnóstico em caso de falha.

### 6. Monitore a primeira execução automatizada

Valide se o processo executou no horário previsto e se os arquivos foram recebidos no diretório esperado.

{{% /steps %}}

{{< details title="Posso disparar o STCP a partir da minha aplicação?" closed="true" >}}
Em arquiteturas próprias, uma aplicação pode acionar o comando do cliente STCP como parte do seu fluxo operacional. O desenho dessa integração depende do ambiente do cliente e deve preservar o controle de concorrência, credenciais e logs da execução.
{{< /details >}}
