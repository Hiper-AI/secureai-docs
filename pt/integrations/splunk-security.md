---
id: splunk-security
title: "Integração com Splunk Security (HEC)"
sidebarTitle: "Splunk"
icon: "/img/icons/splunk.svg"
sidebar_label: "Splunk Security"
description: "Guia de integração: conectando Splunk SIEM com HiperAI via HTTP Event Collector (HEC)"
---

# Integração de segurança Splunk

Guia de Integração: Conectando Splunk SIEM com HiperAI

Este guia descreve as etapas necessárias para configurar o Splunk para receber logs de segurança do HiperAI através do HTTP Event Collector (HEC).

## Escolha como integrar

Há duas formas de integrar o Splunk com o SecureAI. Nas duas, o SecureAI envia os eventos ao HTTP Event Collector (HEC) do seu Splunk, então os passos 1 a 6 deste guia são sempre necessários. O que muda é o que o Splunk faz com esses eventos.

<Tabs>
<Tab title="Opção 1: App oficial (recomendada)">

Instale o app [HiperAI SecureAI](https://splunkbase.splunk.com/app/10907) do Splunkbase. A Hiper AI publica o app, ele é gratuito e funciona no Splunk Enterprise e no Splunk Cloud, versões 9.0 a 10.6. O app adiciona:

- Extração de campos para todos os tipos de origem `secureai:*`.
- O mapeamento para o CIM (modelos Authentication, Alerts, Data Loss Prevention e Change), para que o Splunk Enterprise Security receba os achados do SecureAI.
- O dashboard **SecureAI Overview**: achados de segurança, bloqueios de DLP, logins com falha, decisões do gateway SMLTP, uso de IA por usuário e atividade do agente de endpoint.
- Três alertas de exemplo, que vêm desativados.

<div class="mac-window">
  ![App HiperAI SecureAI no Splunkbase](/img/splunk%20images/0%20-%20Splunkbase%20listing.png)
</div>

Para instalar, no Splunk vá em **Apps > Encontrar mais apps**, procure `HiperAI SecureAI` e clique em **Instalar**. Você também pode baixar o pacote no [Splunkbase](https://splunkbase.splunk.com/app/10907) e enviá-lo em **Apps > Gerenciar apps > Instalar app a partir de arquivo**.

O app pesquisa no índice `secureai_logs`; se você usar outro, altere a macro `secureai_index` em **Configurações > Pesquisa avançada > Macros de pesquisa**.

Depois siga os passos 1 a 6 para configurar o HEC.

</Tab>
<Tab title="Opção 2: Só HEC">

Você não instala nada no Splunk. Os eventos chegam ao índice como JSON e podem ser pesquisados com SPL, mas sem mapeamento para o CIM, sem dashboard e sem alertas de exemplo.

Siga os passos 1 a 6 para configurar o HEC. Se instalar o app depois, ele lê os eventos que já estiverem no índice.

</Tab>
</Tabs>

## Etapa 1: Crie um novo índice

Primeiramente, criaremos um espaço dedicado para armazenar os logs da aplicação.

### A. Na tela inicial do Splunk, navegue até Configurações > Índices.

<div class="mac-window">
  ![Índices de configurações do Splunk](/img/splunk%20images/1%20-%20Splunk%20Integration.png)
</div>

### B. Clique no botão Novo índice no canto superior direito.

### C. Configure o índice:

- **Nome do índice**: `secureai_logs` (o padrão do console do SecureAI e do app; as capturas mostram outro nome)
- Deixe todas as outras opções com seus valores padrão para uma configuração padrão.
- Clique em **Salvar**.

<div class="mac-window">
  ![Configuração do índice Splunk](/img/splunk%20images/2%20-%20Splunk%20Integration.png)
</div>

Seu novo índice agora está criado e pronto para receber dados.

## Etapa 2: ativar o coletor de eventos HTTP (HEC)

A seguir, garantiremos que o Splunk esteja escutando as solicitações de dados recebidas.

### A. Vá para Configurações > Entradas de dados.

<div class="mac-window">
  ![Entradas de dados do Splunk](/img/splunk%20images/3%20-%20Splunk%20Integration.png)
</div>

### B. Em "Entradas locais", clique em HTTP Event Collector.

<div class="mac-window">
  ![Coletor de eventos HTTP do Splunk](/img/splunk%20images/4%20-%20Splunk%20Integration.png)
</div>

### C. No canto superior direito, clique em Configurações globais.

### D. Verifique a seguinte configuração:

- **Todos os tokens**: devem estar habilitados.
- **Ativar SSL**: (opcional) recomendado para ambientes de produção, mas pode ser desativado para testes iniciais.
- **Número da porta HTTP**: certifique-se de que a porta seja 8088.
- Clique em **Salvar**.

<div class="mac-window">
  ![Configurações globais do Splunk HEC](/img/splunk%20images/5%20-%20Splunk%20Integration.png)
</div>

## Etapa 3: Crie o token HEC

O token é a chave de acesso segura que nosso aplicativo usará para autenticar no Splunk.

### A. Retorne à página do Coletor de Eventos HTTP (Configurações > Entradas de Dados > Coletor de Eventos HTTP).

### B. Clique no botão Novo token.

<div class="mac-window">
  ![Botão Novo Token do Splunk](/img/splunk%20images/6%20-%20Splunk%20Integration.png)
</div>

### C. Configuração do token (guia 1):

- **Nome**: `token_secureai_app`
- **Descrição**: (Opcional) Adicione uma breve descrição.
- **Ativar reconhecimento do indexador**: **IMPORTANTE**: certifique-se de que esta caixa de seleção esteja desmarcada.
- Clique em **Avançar**.

<div class="mac-window">
  ![Configuração do token Splunk](/img/splunk%20images/7%20-%20Splunk%20Integration.png)
</div>

### D. Configurações de entrada (guia 2):

- **Tipo de fonte**: Clique em Selecionar. No campo de pesquisa, digite `_json` e selecione-o na lista. Isso diz ao Splunk para esperar dados no formato JSON.
- **Índices permitidos**: Na coluna "Índices disponíveis", encontre o índice que criamos (`secureai_logs`) e clique nele para movê-lo para a coluna "Índices selecionados".
- **Índice padrão**: Selecione `secureai_logs` no menu suspenso.

<div class="mac-window">
  ![Configurações de entrada do Splunk](/img/splunk%20images/8%20-%20Splunk%20Integration.png)
</div>

- Clique em **Revisar** e depois em **Enviar**.

<div class="mac-window">
  ![Revisão e envio do Splunk](/img/splunk%20images/9%20-%20Splunk%20Integration.png)
</div>

### E. Copie o valor do token!

O Splunk agora exibirá o valor do token. Copie-o imediatamente e salve-o em um local seguro. Este é o token que você precisará configurar em nossa aplicação.

<div class="mac-window">
  ![Valor do token Splunk](/img/splunk%20images/10%20-%20Splunk%20Integration.png)
</div>

## Etapa 4: finalizar e compartilhar informações

Você está quase terminando. Apenas uma etapa final.

### A. Reúna as informações

Para completar a integração, o aplicativo precisa das três informações a seguir:

1. **HEC URL**: O endereço do seu servidor Splunk e a porta HEC (por exemplo, `http://splunk.yourcompany.com:8088/services/collector`).
2. **O token HEC**: O valor que você copiou na etapa anterior.
3. **O nome do índice**: O nome do índice que você criou (`secureai_logs`).

<div class="mac-window">
  ![Informações do índice do Splunk](/img/splunk%20images/11%20-%20Splunk%20Integration.png)
</div>

### B. Revise as regras de firewall

Certifique-se de que qualquer firewall entre o servidor de aplicativos e o servidor Splunk permita tráfego na porta HEC (normalmente TCP 8088).

## Etapa 5: Nota sobre o formato dos dados (tipo de origem)

O SecureAI define o tipo de origem de cada evento a partir do tipo de evento: `secureai:<tipo_de_evento>`, por exemplo `secureai:policy_violation` ou `secureai:audit_log`. Esse valor substitui o `_json` que você escolheu para o token, então não é preciso fazer mais nada.

Para pesquisar todos os eventos do SecureAI, use `sourcetype="secureai:*"`, ou a macro `` `secureai_events` `` se você instalou o app. Cada evento chega com seu próprio horário em `_time` (quando aconteceu, não quando chegou) e com o índice que você informou no console.

## Etapa 6: Verifique a integração

Depois de inserir os detalhes de integração no aplicativo SecureAI, você poderá verificar se a conexão está funcionando corretamente.

### A. Teste a conexão

Use o botão "Testar Conexão" em nosso aplicativo. Isso enviará um evento de teste para o seu índice do Splunk.

<div class="mac-window">
  ![Conexão de teste do Splunk](/img/splunk%20images/12%20-%20Splunk%20Integration.png)
</div>

Você verá uma mensagem de sucesso se o evento foi enviado corretamente ou uma mensagem de erro se algum dos dados fornecidos estiver incorreto.

### B. Encontre o evento de teste no Splunk

Para ver se o evento chegou ao Splunk, acesse o aplicativo Search & Reporting.

Na barra de pesquisa, faça uma pesquisa pelo seu índice (por exemplo, `index="secureai_logs"`).

Defina o intervalo de tempo para "Últimas 24 horas". Você deverá ver o log de teste aparecer nos resultados.

<div class="mac-window">
  ![Resultados da pesquisa do Splunk](/img/splunk%20images/13%20-%20Splunk%20Integration.png)
</div>

**Observação**: Dependendo do tráfego de rede e da carga do sistema, às vezes pode levar até 10 minutos para que os logs apareçam no Splunk.

## Feito!

Com essas etapas, sua instância do Splunk está totalmente configurada para integração com SecureAI 😎.