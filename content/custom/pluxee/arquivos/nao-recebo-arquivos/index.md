---
title: "O STCP conecta, mas não recebo arquivos"
weight: 10
---


Se a conexão é estabelecida sem erro, o STCP conseguiu se comunicar com o servidor da Pluxee.

{{% steps %}}

### 1. Execute novamente o STCP

Observe se alguma mensagem de erro é apresentada.

### 2. Verifique se existe erro

Se houver erro, procure o código na seção **Caixa postal e senha**, **Conexão e certificado** ou **Outros erros**.

### 3. Se não houver erro, valide a geração com a Pluxee

Confirme com a Pluxee se os arquivos foram realmente gerados e disponibilizados.

### 4. Confirme a caixa postal

Peça à Pluxee para verificar se os arquivos foram direcionados para o **OID/caixa postal correto**.

### 5. Execute novamente

Depois da confirmação de disponibilização, execute o STCP novamente.

### 6. Se necessário, colete os logs

Caso a Pluxee confirme a disponibilização e o arquivo ainda não seja recebido, colete os logs para análise técnica.

{{% /steps %}}

{{< callout type="info" >}}
Se o STCP conecta normalmente e nenhum arquivo é oferecido durante a sessão, a Riversoft não consegue gerar ou reenviar esse arquivo. A geração e a disponibilização pertencem ao processo da Pluxee.
{{< /callout >}}
