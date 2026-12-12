# 2. Tipos de ataques contra mecanismos de autenticação

Existem diferentes técnicas utilizadas para tentar obter acesso a contas por meio de credenciais. Embora algumas sejam parecidas, cada uma possui características próprias e pode deixar sinais diferentes nos registros de autenticação.

Conhecer essas diferenças ajuda tanto na compreensão das técnicas utilizadas por atacantes quanto na identificação de comportamentos suspeitos em um ambiente corporativo.

## 2.1 Brute Force

O ataque de força bruta consiste em realizar diversas tentativas de autenticação, testando combinações de senhas até encontrar uma que permita o acesso.

Dependendo da estratégia, podem ser utilizadas combinações geradas automaticamente ou listas de possibilidades.

**O que observar:**
- Grande quantidade de tentativas malsucedidas.
- Repetição de tentativas contra uma mesma conta.
- Diversas combinações de senha para um mesmo usuário.
- Origem das tentativas e intervalo entre os eventos.

**Como reduzir o risco:**
- Limitar tentativas de autenticação.
- Implementar mecanismos de bloqueio ou atraso progressivo.
- Utilizar MFA.
- Monitorar eventos de falha e sucesso de autenticação.
- Avaliar o uso de restrições geográficas para autenticação, permitindo acessos somente de regiões compatíveis com a operação da organização, com exceções controladas para usuários autorizados.

## 2.2 Dictionary Attack

Nesse tipo de ataque, são utilizadas listas de senhas conhecidas ou palavras que possuem maior probabilidade de serem utilizadas pelos usuários.

Diferentemente de um brute force que testa combinações de forma mais abrangente, o Dictionary Attack utiliza uma lista previamente preparada, que pode conter senhas comuns, expressões conhecidas e combinações previsíveis.

**O que observar:**
- Tentativas utilizando senhas comuns ou previsíveis.
- Repetição de padrões de autenticação.
- Falhas concentradas em determinadas contas ou serviços.

**Como reduzir o risco:**
- Impedir o uso de senhas comuns ou comprometidas.
- Incentivar o uso de senhas longas e exclusivas.
- Implementar MFA.
- Monitorar tentativas de autenticação suspeitas.
- Avaliar o uso de restrições geográficas para autenticação, permitindo acessos somente de regiões compatíveis com a operação da organização, com exceções controladas para usuários autorizados.
  
## 2.3 Password Spraying

O Password Spraying utiliza uma abordagem diferente: em vez de testar muitas senhas contra uma única conta, o atacante tenta utilizar uma ou poucas senhas comuns em várias contas.

Essa estratégia pode explorar hábitos previsíveis dos usuários e, dependendo da frequência das tentativas, dificultar a identificação por mecanismos que observam apenas o número de falhas em uma conta individual.

## Relação entre informações públicas e senhas previsíveis

Em avaliações de segurança, é importante considerar que informações disponíveis publicamente sobre uma organização, seus colaboradores e sua estrutura podem ser utilizadas para formular hipóteses de senhas previsíveis.

Esse risco aumenta quando usuários adotam combinações relacionadas a nomes, datas, departamentos, serviços ou outros elementos que podem ser facilmente identificados. Credenciais previamente expostas em vazamentos também podem ser utilizadas em tentativas de acesso não autorizado, especialmente quando há reutilização de senhas entre diferentes serviços.

Esse cenário reforça a importância de adotar políticas que impeçam o uso de senhas comprometidas ou previsíveis, incentivar o uso de senhas exclusivas, implementar autenticação multifator (MFA) e monitorar padrões anormais de autenticação.

A segurança das credenciais não depende apenas de sua complexidade, mas também da conscientização dos usuários, da proteção das informações e dos controles aplicados aos mecanismos de autenticação.

**O que observar:**
- Tentativas de autenticação distribuídas entre várias contas.
- Falhas de autenticação com intervalos maiores entre as tentativas.
- Uma mesma origem tentando acessar diferentes usuários.
- Sucesso de autenticação após uma sequência de tentativas suspeitas.
- Contas que apresentam comportamentos diferentes do padrão habitual.

**Como reduzir o risco:**
- Bloquear senhas conhecidas como comprometidas ou muito comuns.
- Evitar padrões previsíveis relacionados à organização.
- Utilizar MFA, preferencialmente com métodos resistentes a phishing.
- Monitorar tentativas distribuídas entre diferentes contas.
- Avaliar o risco de credenciais expostas em vazamentos.
- Avaliar o uso de restrições geográficas para autenticação, permitindo acessos somente de regiões compatíveis com a operação da organização, com exceções controladas para usuários autorizados.

## 2.4 Credential Stuffing

O Credential Stuffing utiliza combinações de usuário e senha obtidas em vazamentos anteriores para tentar acessar outros serviços.

A técnica explora principalmente a reutilização de senhas. Quando uma pessoa utiliza a mesma combinação de credenciais em diferentes plataformas, o comprometimento de um serviço pode facilitar o acesso a outros.

**O que observar:**
- Tentativas de acesso com combinações de credenciais conhecidas por terem sido expostas.
- Tentativas distribuídas entre diferentes contas.
- Acessos originados de locais ou dispositivos incomuns.
- Logins bem-sucedidos após atividades suspeitas.

**Como reduzir o risco:**
- Utilizar senhas diferentes para cada serviço.
- Adotar gerenciadores de senhas.
- Verificar se as credenciais estão presentes em bases de senhas comprometidas.
- Implementar MFA.
- Monitorar acessos anormais e sessões suspeitas.
- Avaliar o uso de restrições geográficas para autenticação, permitindo acessos somente de regiões compatíveis com a operação da organização, com exceções controladas para usuários autorizados.
  
## 2.5 Comparação entre as técnicas

| Técnica | Característica principal |
|---|---|
| Brute Force | Testa diversas combinações de senhas contra uma conta ou serviço. |
| Dictionary Attack | Utiliza listas de senhas e palavras conhecidas. |
| Password Spraying | Testa poucas senhas em várias contas. |
| Credential Stuffing | Utiliza combinações de usuário e senha obtidas em vazamentos. |

## Considerações

Essas técnicas podem apresentar comportamentos semelhantes e até ser utilizadas em conjunto. Por isso, a análise de eventos de autenticação não deve considerar somente a quantidade de falhas.

É importante avaliar a origem, a distribuição das tentativas, as contas envolvidas, os intervalos entre os eventos e a existência de acessos bem-sucedidos.

O caso observado no pentest reforça um ponto importante: uma política de senhas não deve se limitar à exigência de letras maiúsculas, minúsculas, números e caracteres especiais. É necessário considerar a previsibilidade das combinações e o histórico de exposição das credenciais.

Na perspectiva de Blue Team, a identificação desses padrões permite melhorar as políticas de autenticação e direcionar os mecanismos de monitoramento para comportamentos que poderiam passar despercebidos.
