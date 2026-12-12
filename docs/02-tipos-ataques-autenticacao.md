# 2. Tipos de ataques contra mecanismos de autenticação

Existem diferentes técnicas utilizadas para tentar obter acesso a contas e sistemas por meio de credenciais. Embora algumas apresentem características semelhantes, cada uma possui uma abordagem própria e pode gerar diferentes padrões de atividade nos registros de autenticação.

Conhecer essas técnicas é importante tanto para compreender o comportamento de possíveis atacantes quanto para identificar atividades suspeitas, avaliar riscos e aprimorar os controles de segurança de um ambiente.

## 2.1 Brute Force

O ataque de força bruta consiste em realizar diversas tentativas de autenticação, testando diferentes combinações de senhas até encontrar uma que permita o acesso.

A técnica pode envolver tentativas automatizadas e um grande número de combinações. Dependendo dos mecanismos de proteção existentes, a quantidade de tentativas e a frequência dos eventos podem variar.

**O que observar:**

- Grande quantidade de tentativas malsucedidas de autenticação.
- Repetição de tentativas contra uma mesma conta.
- Diversas tentativas de acesso originadas de um mesmo endereço IP.
- Variações na frequência e nos intervalos entre as tentativas.
- Possíveis autenticações bem-sucedidas após uma sequência de falhas.

**Como reduzir o risco:**

- Implementar limitação de tentativas de autenticação.
- Utilizar mecanismos de bloqueio temporário ou atraso progressivo.
- Adotar autenticação multifator (MFA).
- Monitorar eventos de falha e sucesso de autenticação.
- Aplicar políticas de proteção contra tentativas automatizadas.

## 2.2 Dictionary Attack

No Dictionary Attack, são utilizadas listas de senhas conhecidas, palavras comuns e combinações que apresentam maior probabilidade de serem utilizadas pelos usuários.

Diferentemente da força bruta tradicional, que pode testar um conjunto amplo de combinações, essa técnica utiliza listas previamente preparadas, reduzindo o universo de possibilidades consideradas.

As listas podem conter senhas muito utilizadas, expressões conhecidas, variações de palavras e combinações previsíveis.

**O que observar:**

- Sequências de tentativas de autenticação malsucedidas.
- Repetição de padrões de acesso contra determinadas contas.
- Tentativas concentradas em serviços que utilizam autenticação por senha.
- Diferentes origens realizando atividades semelhantes.
- Possíveis acessos bem-sucedidos após tentativas suspeitas.

**Como reduzir o risco:**

- Impedir o uso de senhas comuns, fracas ou previamente comprometidas.
- Incentivar a utilização de senhas longas e exclusivas.
- Adotar MFA.
- Utilizar mecanismos de verificação de senhas comprometidas.
- Monitorar padrões anormais de autenticação.

## 2.3 Password Spraying

O Password Spraying utiliza uma abordagem diferente: em vez de testar diversas senhas contra uma única conta, o atacante tenta utilizar uma ou poucas senhas comuns em várias contas.

Essa estratégia pode explorar hábitos previsíveis dos usuários e, dependendo da frequência das tentativas, dificultar a identificação por mecanismos que observam apenas o número de falhas em uma conta individual.

Uma característica importante é a distribuição das tentativas entre diferentes usuários. Dessa forma, mesmo que cada conta apresente poucas falhas individualmente, a análise conjunta dos eventos pode revelar um comportamento suspeito.

**O que observar:**

- Tentativas de autenticação distribuídas entre várias contas.
- Uma mesma origem tentando acessar diferentes usuários.
- Intervalos entre tentativas que podem indicar uma atividade automatizada e controlada.
- Padrões semelhantes de falha em diferentes contas.
- Autenticações bem-sucedidas após uma sequência de tentativas suspeitas.

**Como reduzir o risco:**

- Bloquear o uso de senhas comuns ou previamente comprometidas.
- Evitar combinações previsíveis relacionadas a informações pessoais ou organizacionais.
- Implementar MFA, preferencialmente com métodos resistentes a phishing.
- Monitorar tentativas distribuídas entre diferentes contas.
- Avaliar os eventos de autenticação de forma correlacionada, e não apenas individualmente.
- Utilizar políticas de acesso condicional e controles adicionais de autenticação.

## 2.4 Credential Stuffing

O Credential Stuffing utiliza combinações de usuário e senha obtidas em vazamentos anteriores para tentar acessar outros serviços.

A técnica explora principalmente a reutilização de credenciais. Quando uma pessoa utiliza a mesma combinação de usuário e senha em diferentes plataformas, o comprometimento de um serviço pode facilitar tentativas de acesso a outras contas.

Diferentemente do Dictionary Attack, que utiliza listas de senhas prováveis, o Credential Stuffing trabalha com combinações de credenciais que já foram expostas ou obtidas anteriormente.

**O que observar:**

- Tentativas de autenticação com padrões associados ao uso de credenciais previamente expostas.
- Atividades de acesso distribuídas entre diferentes contas.
- Tentativas originadas de endereços IP, dispositivos ou localidades incomuns.
- Aumento de falhas de autenticação em diferentes serviços.
- Logins bem-sucedidos seguidos de atividades fora do comportamento habitual do usuário.

**Como reduzir o risco:**

- Utilizar senhas exclusivas para cada serviço.
- Incentivar o uso de gerenciadores de senhas confiáveis.
- Verificar a exposição de credenciais em bases de dados de vazamentos.
- Implementar MFA.
- Monitorar acessos anormais e atividades suspeitas após a autenticação.
- Adotar mecanismos de detecção de credenciais comprometidas.

## 2.5 Relação entre informações públicas e senhas previsíveis

Informações disponíveis publicamente sobre uma organização, seus colaboradores e sua estrutura podem ser utilizadas para formular hipóteses de senhas previsíveis.

Esse risco aumenta quando usuários adotam combinações relacionadas a nomes, datas, departamentos, serviços ou outros elementos que podem ser facilmente identificados. Credenciais previamente expostas em vazamentos também podem ser utilizadas em tentativas de acesso não autorizado, especialmente quando há reutilização de senhas entre diferentes serviços.

Esse cenário demonstra que uma senha pode atender a determinados requisitos de complexidade e ainda assim ser previsível. A inclusão de números e caracteres especiais, por si só, não garante proteção quando a estrutura utilizada é conhecida ou facilmente dedutível.

Por isso, a segurança das credenciais não depende apenas das regras de composição. Também é necessário considerar o histórico de exposição, a previsibilidade das combinações e os hábitos dos usuários.

## 2.6 Comparação entre as técnicas

| Técnica | Característica principal |
|---|---|
| Brute Force | Testa diversas combinações de senhas contra uma conta ou serviço. |
| Dictionary Attack | Utiliza listas de senhas e palavras conhecidas ou prováveis. |
| Password Spraying | Testa uma ou poucas senhas em várias contas. |
| Credential Stuffing | Utiliza combinações de usuário e senha obtidas em vazamentos. |

Embora sejam técnicas distintas, elas podem apresentar comportamentos semelhantes e até ser utilizadas em conjunto, dependendo do objetivo e da estratégia adotada.

## Considerações

A identificação dessas técnicas exige uma análise que considere não apenas a quantidade de falhas de autenticação, mas também a distribuição das tentativas, as contas envolvidas, as origens das conexões, os intervalos entre os eventos e a existência de acessos bem-sucedidos.

Outro ponto importante é compreender que a proteção das credenciais não se limita à complexidade das senhas. Informações públicas, padrões previsíveis, reutilização de credenciais e vazamentos anteriores também podem contribuir para o comprometimento de contas.

Na perspectiva de Blue Team, conhecer essas técnicas permite aprimorar os mecanismos de monitoramento, identificar comportamentos que poderiam passar despercebidos em análises isoladas e direcionar medidas preventivas de acordo com os riscos identificados.
