# 1. Fundamentos de autenticação e análise de tentativas de acesso

## Um cenário observado em ambiente corporativo

Recentemente, na empresa onde atuo, recebemos um alerta relacionado à utilização de contas honeytoken com privilégios administrativos (admin/root).

Ao iniciar a análise, identifiquei que o firewall mantinha a porta 1701 aberta, com o serviço L2TP ativo. Era uma configuração aparentemente legada, pois o serviço não estava sendo utilizado naquele ambiente.

Nos logs, identifiquei duas tentativas de acesso originadas de um endereço IP localizado na Alemanha. Ao consultar a reputação desse endereço no AbuseIPDB, encontrei diversos registros relacionados a brute force e outras atividades suspeitas.

Apesar do histórico negativo do IP, o comportamento observado naquele evento não correspondia ao padrão clássico de força bruta. Foram registradas apenas duas tentativas, com um intervalo aproximado de uma hora entre elas.

Como medida de contenção, realizei o bloqueio do endereço IP no firewall e nas ferramentas de segurança da Microsoft (Microsoft Defender), além da desativação do serviço/porta exposta.

Esse caso reforçou a importância de analisar o contexto de cada alerta. Um endereço com histórico de atividades maliciosas merece atenção, mas a classificação de um incidente deve considerar também os eventos registrados, a frequência das tentativas e o serviço que está sendo acessado.

## O que observar em tentativas de autenticação

Em uma análise desse tipo, alguns pontos merecem atenção:

- Quantidade de tentativas de autenticação e intervalo entre elas.
- Origem dos acessos e reputação dos endereços IP.
- Contas utilizadas nas tentativas, principalmente contas administrativas ou que não deveriam ser utilizadas.
- Serviços expostos externamente e portas que não possuem necessidade operacional.
- Eventos de autenticação bem-sucedidos após várias tentativas malsucedidas.
- Alertas relacionados a contas honeytoken.

As contas honeytoken são especialmente úteis porque funcionam como indicadores de atividade suspeita. Como não deveriam ser utilizadas em operações normais, qualquer tentativa de acesso a essas contas merece investigação.

## Medidas de prevenção e mitigação

Algumas medidas importantes para reduzir os riscos relacionados a ataques contra mecanismos de autenticação:

**1. Limitação de tentativas**

Implementar mecanismos de limitação de tentativas de autenticação, com bloqueio temporário ou controles adicionais após determinado número de falhas. É importante considerar o risco de bloqueios indevidos e ataques de negação de serviço contra contas legítimas.

**2. Autenticação multifator (MFA)**

O MFA adiciona uma camada de proteção caso uma senha seja descoberta ou comprometida. Mesmo que um atacante tenha a senha correta, ainda precisará passar por uma segunda etapa de autenticação.

**3. Política de senhas**

Utilizar senhas longas, exclusivas e difíceis de adivinhar. Uma boa política deve considerar tamanho, reutilização e verificação contra senhas conhecidas como comprometidas. A complexidade também é importante, mas não deve ser o único critério. Outro ponto importante é não manter senhas salvas em navegadores, pois são susceptíveis a coleta por infosteelers, caso você não tenha um cofre de senhas, passe a utilizar o Keepass, solução gratuita e muito mais segura comparada a navegadores. 

**4. Revisão de serviços expostos**

Manter somente os serviços necessários em funcionamento e revisar periodicamente as regras de firewall. Configurações antigas podem deixar portas abertas sem uma justificativa operacional.

**5. Monitoramento e resposta**

Centralizar e analisar os logs de autenticação, acompanhar alertas de segurança e investigar comportamentos fora do padrão. O bloqueio de IPs suspeitos pode fazer parte da resposta, mas não substitui a correção da exposição ou da configuração que permitiu a tentativa.

## Considerações

Esse tipo de ocorrência mostra que nem todo alerta relacionado a um endereço suspeito representa necessariamente um ataque de força bruta. A análise precisa considerar o comportamento observado e o contexto do ambiente.

Também reforça a importância de revisar configurações legadas. Um serviço ativo e sem utilização pode representar uma exposição desnecessária, mesmo que não exista uma vulnerabilidade conhecida associada a ele.
