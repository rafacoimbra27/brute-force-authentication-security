# 5. Detecção, prevenção e resposta a ataques de autenticação

Compreender como os ataques contra mecanismos de autenticação funcionam é apenas uma parte do trabalho de segurança. Também é necessário identificar essas atividades, avaliar seus impactos e adotar medidas para impedir que uma tentativa de acesso resulte em comprometimento.

Na perspectiva de Blue Team, o monitoramento dos eventos de autenticação e a correlação de informações de diferentes fontes são fundamentais para identificar comportamentos suspeitos.

## 5.1 Monitoramento de eventos de autenticação

Os registros de autenticação podem fornecer informações importantes sobre tentativas de acesso aos sistemas.

Entre os principais pontos que devem ser observados estão:

- Tentativas malsucedidas de autenticação.
- Acessos realizados em horários incomuns.
- Origem dos acessos e endereços IP envolvidos.
- Tentativas contra contas administrativas.
- Autenticações originadas de locais ou dispositivos incomuns.
- Sucessos de autenticação após uma sequência de falhas.
- Tentativas de utilização de contas que não deveriam ser usadas.

A análise isolada de um evento nem sempre é suficiente para identificar uma ameaça. Por isso, é importante observar o comportamento ao longo do tempo e correlacionar informações de diferentes fontes.

## 5.2 Identificação de padrões suspeitos

Cada técnica de ataque pode apresentar características diferentes.

No brute force, pode existir uma concentração de tentativas contra uma mesma conta.

No password spraying, as tentativas podem ser distribuídas entre várias contas, utilizando poucas senhas.

No credential stuffing, o atacante pode utilizar combinações de credenciais previamente expostas.

Por esse motivo, mecanismos de monitoramento precisam considerar não apenas a quantidade de falhas, mas também a distribuição das tentativas, os intervalos entre os eventos e as características das contas envolvidas.

Outro ponto importante é avaliar a reputação dos endereços IP envolvidos. Serviços de inteligência de ameaças podem ajudar nessa análise, mas uma reputação negativa não significa, isoladamente, que houve comprometimento.

## 5.3 Contas honeytoken

As contas honeytoken são recursos utilizados para identificar atividades suspeitas.

São contas ou credenciais preparadas para não serem utilizadas em operações normais. Dessa forma, qualquer tentativa de acesso pode gerar um alerta para investigação.

Esse mecanismo pode ser especialmente útil para identificar tentativas de acesso a contas privilegiadas ou credenciais que não deveriam estar em uso.

Entretanto, o alerta precisa ser investigado. É importante verificar a origem da tentativa, o serviço envolvido, os registros relacionados e a possibilidade de comprometimento de outras contas.

## 5.4 Prevenção de ataques

A prevenção deve envolver diferentes camadas de segurança.

**Política de senhas**

- Exigir senhas longas e exclusivas.
- Bloquear senhas conhecidas como comprometidas ou muito comuns.
- Evitar combinações previsíveis relacionadas à organização ou aos usuários.
- Incentivar o uso de gerenciadores de senhas.
- Evitar reutilização de credenciais entre serviços.

**Autenticação multifator (MFA)**

O MFA adiciona uma camada de proteção além da senha. Sempre que possível, devem ser priorizados métodos resistentes a phishing, como passkeys e chaves de segurança.

**Proteção contra tentativas automatizadas**

Implementar mecanismos de limitação de tentativas, bloqueios temporários, atrasos progressivos e controles adaptativos de autenticação.

Esses mecanismos precisam ser configurados com cuidado para evitar bloqueios indevidos e possíveis ataques de negação de serviço contra contas legítimas.

**Restrição de acesso**

Avaliar a utilização de políticas de acesso condicional, restrições geográficas, dispositivos confiáveis e outras condições relacionadas ao contexto da autenticação.

**Redução da exposição**

Manter somente os serviços necessários disponíveis, revisar regras de firewall e desativar serviços que não possuem finalidade operacional.

## 5.5 Resposta a incidentes

Quando uma tentativa suspeita é identificada, a resposta deve considerar o contexto e a criticidade do evento.

Uma sequência de ações pode incluir:

1. Identificar a conta, o serviço e a origem envolvidos.
2. Analisar os registros de autenticação e eventos relacionados.
3. Verificar se houve autenticação bem-sucedida.
4. Avaliar se outras contas ou serviços foram afetados.
5. Aplicar medidas de contenção, como bloqueio de origem ou restrição de acesso.
6. Revogar sessões e redefinir credenciais quando houver evidências de comprometimento.
7. Corrigir a exposição ou configuração que permitiu a atividade.
8. Registrar o incidente e acompanhar os eventos posteriores.

O bloqueio de um endereço IP pode ser uma medida válida de contenção, mas não deve ser considerado a solução definitiva. A atividade pode continuar a partir de outras origens.

## 5.6 Ferramentas e fontes de informação

A identificação de atividades suspeitas pode envolver diferentes ferramentas e fontes:

- **Microsoft Defender:** recursos de proteção, alertas e investigação de atividades suspeitas nos ambientes cobertos pela solução.
- **Logs de autenticação:** registros dos sistemas operacionais, diretórios, aplicações e serviços.
- **Firewall:** informações sobre conexões, origens, destinos e serviços acessados.
- **Inteligência de ameaças:** informações sobre reputação de IPs, domínios e indicadores de comprometimento.
- **SIEM:** centralização, correlação e análise de eventos provenientes de diferentes fontes.

A combinação dessas informações permite construir uma visão mais completa de uma ocorrência e reduzir a dependência de análises isoladas.

## 5.7 Considerações

A segurança dos mecanismos de autenticação não depende de uma única ferramenta ou política.

É necessário combinar controles preventivos, monitoramento contínuo e procedimentos de resposta a incidentes.

Na prática, identificar uma tentativa de acesso suspeita é importante, mas compreender se houve comprometimento, qual foi a exposição e como evitar uma nova ocorrência é o que permite melhorar efetivamente a segurança do ambiente.
