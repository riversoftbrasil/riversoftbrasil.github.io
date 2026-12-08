---
title: "Como identificar se o problema está no STCP ou na Pluxee"
weight: 5
---

Use este diagnóstico quando o arquivo esperado não for recebido e ainda não estiver claro se o problema está na comunicação ou na geração/disponibilização do arquivo.

{{% steps %}}

### 1. Execute o STCP OFTP Client

Inicie o perfil normalmente e observe as mensagens exibidas.

### 2. Existe uma mensagem de erro?

Se houver um código de erro, siga primeiro a página correspondente desta documentação.

Exemplos:

- **503** — OID não cadastrado ou incorreto
- **504** — senha incorreta
- **508** — caixa postal bloqueada
- **20001** — endereço/certificado
- **412** — estrutura de diretórios
- **MSG0110 / MSG0161** — execução incorreta do cliente

### 3. A conexão termina sem erro?

Se o STCP conecta normalmente e não existe erro técnico, a comunicação com o servidor está funcionando.

### 4. Nenhum arquivo foi oferecido durante a conexão?

Nesse cenário, verifique com a Pluxee se:

- o arquivo foi gerado;
- o estabelecimento está parametrizado;
- o produto está habilitado;
- o arquivo foi direcionado para a caixa postal/OID correto;
- existe algum processamento pendente nas plataformas Pluxee/Wizeo/Araras.

### 5. A Pluxee confirmou que o arquivo foi disponibilizado?

Execute novamente o STCP.

Se o arquivo continuar não sendo recebido, colete os logs do sistema e da comunicação para análise técnica.

{{% /steps %}}

{{< callout type="info" >}}
A Riversoft consegue verificar o comportamento do **software STCP e da sessão de comunicação**. A Riversoft não consegue validar internamente a geração de um arquivo que ainda não foi disponibilizado pela Pluxee.
{{< /callout >}}

{{< details title="Resumo rápido" closed="true" >}}

**Há erro no STCP:** siga o procedimento do código apresentado.

**Conecta sem erro, mas não há arquivo:** validar geração, parametrização e disponibilização com a Pluxee.

**Pluxee confirmou disponibilização, mas o arquivo ainda não chegou:** coletar os logs para análise.

{{< /details >}}
