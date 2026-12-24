# Cryptojacking no servidor que monitorava o ambiente

**Resposta a incidentes · Linux · Wazuh · Análise de logs**

O primeiro sinal foi a CPU no limite. A investigação revelou dois problemas no mesmo servidor. Um minerador de Monero rodava com privilégios de root e parte das fontes de log do Wazuh havia parado de alimentar o SIEM.

O desafio era conter o processo, descobrir como ele voltava a executar e determinar quanto da atividade do ambiente ainda era possível reconstruir.

> Estudo de caso anonimizado a partir de um atendimento real. A sequência é relativa e os intervalos são aproximados. Os registros brutos, comandos, endereços, identificadores e arquivos coletados foram omitidos.

## Como a investigação mudou de direção

**1. O que explicava o consumo de CPU?** A inspeção dos processos e das conexões ativas mostrou um executável de mineração em comunicação com um serviço de mineração. Havia também um segundo processo dedicado a manter a execução.

**2. Como o minerador chegou ao servidor?** O histórico da API mostrou uma requisição inicialmente recusada, seguida de acesso autenticado com uma conta administrativa a partir da mesma origem externa. O registro de leitura e alteração da configuração, seguido pelo reinício do serviço, coincidiu com o início da execução pelo coletor de logs. A sequência ligou o processo à configuração do próprio SIEM.

**3. O que mais mudou?** A comparação com uma cópia de configuração anterior revelou a remoção de entradas responsáveis por fontes de log. Parte dos arquivos de origem permaneceu disponível. Durante a lacuna, a ausência de alertas no console deixou de ser um sinal confiável sobre o ambiente.

**4. Como separar atividade legítima de atividade suspeita?** Outra origem externa apareceu no histórico da API. A validação com a equipe responsável confirmou que ela pertencia a uma integração autorizada. Essa origem foi excluída da lista de indicadores.

## Linha do tempo

| Momento aproximado | Evidência ou ação | Relevância |
| --- | --- | --- |
| Início | Acesso autenticado pela API, alteração de configuração e reinício | Ponto de partida para revisar o servidor |
| Pouco depois | Coletor inicia a execução, seguida pelo minerador e pelo processo supervisor | Explica o consumo de recursos e a possibilidade de reinício |
| Dia seguinte, antes da detecção | Uma fonte de logs volta durante outro atendimento | A recuperação da telemetria foi parcial |
| Detecção, cerca de um dia após o início | CPU no limite e identificação do minerador | Início da contenção |
| Primeira meia hora de resposta | Restrição de rede e encerramento do minerador | Uma nova tentativa de download pelo supervisor foi bloqueada |
| Cerca de uma hora de resposta | Remoção do supervisor, preservação de artefatos e restauração da configuração | Retomada das fontes de log identificadas |
| Etapa seguinte | Troca de senhas, renovação de chaves de autenticação e restrição persistente do acesso à API | Redução da exposição da interface administrativa |

## Por que a ordem da contenção importou

A equipe aplicou os bloqueios de rede antes de encerrar o minerador. Quando o processo foi interrompido, o supervisor tentou baixar o componente novamente. O bloqueio impediu essa tentativa. O comportamento observado confirmou que encerrar apenas o processo de alto consumo teria deixado o mecanismo de recuperação ativo.

## O que as evidências sustentam

| Pergunta | Conclusão | Limite |
| --- | --- | --- |
| A API foi usada? | Houve uso autenticado da conta a partir de origem externa e alteração de configuração. | A forma de obtenção da credencial permanece desconhecida. |
| Qual foi o impacto? | Execução como root, consumo de CPU e perda parcial de visibilidade. | A investigação não conseguiu excluir outras ações no intervalo. |
| Houve acesso a outros segredos? | O privilégio obtido justificou tratar as credenciais locais como potencialmente expostas. | A leitura ou exfiltração desses dados não foi comprovada. |
| A máquina ficou íntegra? | O incidente foi contido. As verificações realizadas não identificaram persistência adicional. | Sem reconstrução do servidor, a integridade completa permaneceu incerta. |

Não houve captura integral do disco durante o atendimento. Um dos componentes intermediários também ficou indisponível para análise. Essas lacunas restringiram a reconstrução das ações executadas com privilégio elevado.

## O que eu monitoraria a partir desse caso

- **Acesso administrativo** — correlacionar a origem e o usuário da API com mudanças de configuração e reinícios fora de uma janela de manutenção.
- **Comportamento do coletor** — investigar processos inesperados iniciados pelo serviço de coleta e conexões de saída fora do padrão.
- **Cobertura de logs** — acompanhar o último evento de cada fonte crítica e diferenciar falta de atividade de interrupção da coleta.
- **Recuperação** — testar a restauração com uma configuração de referência e confirmar a chegada de um evento conhecido de cada fonte.

Esses itens são propostas de acompanhamento. O resultado documentado do atendimento foi a contenção com restauração das fontes identificadas, sujeita às limitações descritas acima.
