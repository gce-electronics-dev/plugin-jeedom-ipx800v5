# Lista de mudanças IPX 800 V5

>**IMPORTANTE**
>
>Como lembrete, se não houver informações sobre a atualização, isso significa que se trata apenas da atualização da documentação, tradução ou texto

# Versão 1.2.1 – dezembro de 2026

- Os comandos existentes já não são alterados ao atualizar o plugin ou ao guardar um equipamento: o nome, o tipo e o tipo de ação (Toggle, Set On, Set Off) personalizados são mantidos
- Apenas os novos comandos recebem o nome definido no IPX800 V5 e o tipo de ação Toggle por defeito

# Versão 1.2.0 – 19/09/2025

- Compatibilidade com Debian 12 / PHP 8: correção da paragem do daemon (erro "Non-static method GCE_IPX800V5::get() cannot be called statically")
- Remoção de um cabeçalho HTTP inválido nos comandos enviados ao IPX800 V5

# 27/12/2023

- Correção do arranque do daemon

# 22/12/2023

- Correção de um erro no centro de mensagens devido a um erro de escrita (slef → self)

# 12/12/2023

- Otimização da atualização do valor dos comandos (evita uma espera de cerca de 2 minutos em cada atualização)
- Adicionado o campo Estado

# 19/04/2022 – Primeira versão estável

- Correção da leitura dos valores analógicos

# 22/12/2021 – Beta

- Suporte dos IPX800 V4 ligados ao IPX800 V5

# 17/12/2021 – Beta

- Adicionados os comandos On/Off nas entradas/saídas
- Adicionado o estado On/Off do X-Dimmer
- Separação entre comandos de estado e comandos de ação

# 26/11/2021 – Primeira versão beta

- Controlo das IO
- Controlo dos valores analógicos
- Criação dos presets
