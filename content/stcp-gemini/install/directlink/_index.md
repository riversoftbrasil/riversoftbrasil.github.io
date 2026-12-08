---
title: "STCP Directlink"
# sidebar:
#   exclude: true
cascade:
  type: docs
weight: 35
next: /stcp-gemini/install/portal/install/
prev: /stcp-gemini/install/api/execute/
---

## O que é o STCP Directlink?
 
O **STCP DirectLink** é uma aplicação que integrada ao **STCP Gemini Server** (Linux) ou **STCP OFTP Server Enterprise** (Windows), oferece uma solução segura, simples e robusta para transferência de arquivos gerenciada (Managed File Transfer). 

Todo o processo de download e upload através do **STCP DirectLink** é totalmente rastreado, com as informações de usuário, data e hora que ocorreram os eventos, filtro de arquivos, filtro de horário,roteamento e muito mais.

Com o **STCP DirectLink** é possível realizar o upload de um arquivo e notificar através de E-Mail, SMS ou WhatsApp (celular) um contato para receber o link seguro para download.

{{< callout type="info" >}}
O **link seguro** para **download** identifica qual a **conta de email** ou **número do celular** está vinculado ao arquivo e só permite o **download** com a utilização de um **código de segurança**.
{{< /callout >}}

{{< callout type="warning" >}}
O **código de segurança** é encaminhado somente para o **email** ou **celular** vinculado ao arquivo e tem um **tempo de vida**.
{{< /callout >}}

Para possibilitar a integração de forma ágil, o **STCP DirectLink** também disponibiliza uma **API (Application Program Interface)** no padrão **RestFull** através do protocolo **https**.

## Segurança e Privacidade

A segurança é um dos pilares do **STCP DirectLink**. Todas as transações são criptografadas, e o sistema oferece uma arquitetura de autenticação robusta, assegurando que apenas usuários autorizados tenham acesso às funcionalidades. Além disso, **não utilizamos cookies**, proporcionando um ambiente mais privado e sem o uso de mecanismos de rastreamento. 

## Instalação

Consulte a seção **[Instalação](install/)** para obter os procedimentos necessários para instalar o STCP Directlink no ambiente.

## Configuração

Consulte a seção **[Configuração](config/)** para obter as orientações de configuração e preparação do componente para utilização.