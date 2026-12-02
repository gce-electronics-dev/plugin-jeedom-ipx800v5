# Plugin GCE IPX800 V5

Este plugin permite controlar um **IPX800 V5** da GCE Electronics e as suas extensões a partir do Jeedom: comando das saídas e leitura do estado das entradas, saídas e valores analógicos.

# Requisitos

- Um IPX800 V5 acessível a partir do Jeedom na rede local
- Uma chave API criada na interface do IPX800 V5
- Jeedom V4, em Debian 11 ou Debian 12 (versão 1.2.0 ou superior do plugin)

# Configuração do plugin

Após instalar o plugin a partir do Market, ative-o.

- **Frequência de consulta em segundos**: intervalo entre duas consultas do IPX800 V5 pelo daemon (1 segundo por defeito). Aumente este valor para reduzir a carga no IPX800 V5.

> **Importante**
>
> Após alterar a frequência, reinicie o daemon para que seja tida em conta.

A página de configuração mostra também o estado do daemon que consulta regularmente os IPX800 V5.

# Adicionar um equipamento

Os equipamentos estão disponíveis em **Plugins > Protocolo domótico > GCE IPX800V5**. Clique em **Adicionar** e preencha:

- **Nome do equipamento IPX800**: nome do equipamento no Jeedom
- **Objeto pai**: objeto ao qual o equipamento pertence
- **Ativar**: ativa o equipamento
- **Visível**: mostra o equipamento no dashboard
- **Categoria**: categorias do equipamento
- **IP**: endereço IP do IPX800 V5. Se o IPX800 V5 não utilizar a porta 80, acrescente a porta (exemplo: `192.168.1.1:3552`)
- **Chave API**: «API Key» criada na interface do IPX800 V5

Crie um equipamento por cada IPX800 V5.

# Criação automática dos comandos

O separador **Equipamento** propõe quatro grupos de caixas de verificação:

- **Comandos IPX por defeito**: relés, entradas digitais, entradas analógicas, coletores abertos do IPX800 V5
- **Comandos IPX800 V4 por defeito**: IPX800 V4 ligados ao IPX800 V5
- **Comandos de objetos por defeito**: Ping Watchdog, Termóstato, Contador
- **Comandos de extensões por defeito**: X-8R, X-8D, X-24D, X-4VR, X-4FP, X-Dimmer, X-PWM, X-THL, X-010V, X-200, X-400. Para cada extensão, selecione a instância e depois os canais pretendidos (ou **Canal All**).

Ao guardar o equipamento, o plugin consulta o IPX800 V5 e cria os comandos correspondentes, com os nomes definidos no IPX800 V5. Os comandos de ação das saídas são criados em modo **Toggle**.

> **Nota**
>
> A criação automática só funciona se o IPX800 V5 responder, se o IP e a chave API forem válidos e se o elemento existir no IPX800 V5. Exemplo: ao selecionar X4VR, X4VR 0 e o canal 1, os comandos só serão criados se a extensão X-4VR n.º 0 estiver declarada no IPX800 V5.

> **Importante**
>
> Desde a versão 1.2.1, os comandos existentes já não são alterados ao guardar o equipamento ou ao atualizar o plugin: pode renomeá-los e alterar o tipo de ação (Toggle, Set On, Set Off) sem perder as suas definições.

> **Importante**
>
> Desmarcar uma caixa elimina os comandos correspondentes. Os cenários e virtuais que os utilizem terão de ser atualizados.

# Comandos manuais

No separador **Comandos**, também pode criar comandos manualmente.

## Info

- **IO**: estado de uma entrada/saída digital, com o seu **IO id**
- **Analog**: valor de uma entrada analógica, com o seu **Analog ID**

## Ação

- **IO**: comando de uma saída, com o seu **IO id** e o tipo de ação:
  - **Toggle**: inverte o estado da saída
  - **Set On**: coloca a saída a 1
  - **Set Off**: coloca a saída a 0
- **Analog**: atribui um **Valor** a uma variável analógica, com o seu **Analog id**

Os identificadores (`_id`) das IO e das variáveis analógicas são os da API do IPX800 V5 (`/api/core/io` e `/api/core/ana`).

# Suporte

Para qualquer questão, visite o [fórum da GCE Electronics](https://forum.gce-electronics.com), categoria Placas Ethernet IPX800.
