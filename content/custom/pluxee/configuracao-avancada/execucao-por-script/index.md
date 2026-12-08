---
title: "Executar o STCP por script ou processo externo"
weight: 40
---

É possível incorporar a execução do cliente STCP a um processo automatizado, desde que o ambiente utilize o modo de execução suportado pela aplicação.

## Cenário típico

Uma aplicação ou script pode:

1. iniciar a execução do cliente STCP;
2. aguardar a conclusão do processo;
3. verificar o código de retorno e os logs;
4. processar os arquivos recebidos;
5. registrar o resultado no sistema do cliente.

{{< callout type="info" >}}
A automação executa o **cliente de transferência**. Os arquivos continuam sendo disponibilizados pela Pluxee e transferidos através do STCP/OFTP.
{{< /callout >}}

## Cuidados

- evite iniciar duas execuções simultâneas para o mesmo perfil;
- proteja as credenciais da caixa postal;
- mantenha os logs;
- trate falhas de conexão;
- só processe arquivos após a conclusão da transferência.
