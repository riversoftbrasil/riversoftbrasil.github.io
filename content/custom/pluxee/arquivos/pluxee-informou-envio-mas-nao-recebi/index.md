---
title: "A Pluxee informou que enviou o arquivo, mas eu não recebi"
weight: 25
---

Use este procedimento quando a Pluxee informar que o arquivo foi enviado ou disponibilizado, mas ele não aparecer no ambiente do cliente.

{{% steps %}}

### 1. Confirme a caixa postal

Valide com a Pluxee qual **OID/caixa postal** recebeu o arquivo.

Compare esse OID com o perfil configurado no STCP.

### 2. Confirme o produto

Verifique se o arquivo pertence ao produto correto, por exemplo:

- Benefícios;
- Frota;
- outro produto ou operação Pluxee.

Uma mesma empresa pode possuir configurações distintas por produto.

### 3. Confirme o estabelecimento e o período

Valide:

- CNPJ/estabelecimento;
- período do arquivo;
- tipo de arquivo;
- data aproximada da disponibilização.

### 4. Execute o perfil correto

Se houver múltiplas caixas postais, execute o atalho correspondente ao OID informado pela Pluxee.

### 5. Observe a sessão

Se o STCP conectar sem erro e ainda assim não houver arquivo disponível, peça à Pluxee para confirmar **em qual caixa postal o arquivo foi efetivamente colocado**.

### 6. Se a Pluxee confirmar a caixa correta, colete os logs

Envie os logs do sistema e da comunicação para análise técnica.

{{% /steps %}}

{{< details title="E arquivos retroativos ou reprocessados?" closed="true" >}}
A geração e o reprocessamento de arquivos retroativos são realizados pela Pluxee. Depois que o arquivo for disponibilizado na caixa postal, o STCP poderá recebê-lo normalmente.
{{< /details >}}
