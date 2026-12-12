# 4. Ambientes de laboratório e metodologia de testes

Para estudar técnicas de autenticação e compreender como ferramentas de auditoria funcionam, é importante utilizar ambientes controlados.

A utilização de máquinas virtuais permite criar cenários isolados, nos quais é possível testar ferramentas, observar comportamentos e analisar resultados sem colocar sistemas de produção em risco.

## 4.1 Kali Linux

O Kali Linux é uma distribuição Linux voltada à segurança da informação e aos testes de intrusão.

Disponibiliza diversas ferramentas utilizadas em atividades de reconhecimento, análise de vulnerabilidades, auditoria de autenticação e testes de segurança.

Durante o treinamento da DIO, o Kali Linux foi utilizado como referência para estudar ferramentas como Medusa, Hydra e outras soluções voltadas à segurança ofensiva.

Também é uma distribuição que permite organizar diferentes ferramentas em um único ambiente de trabalho.

## 4.2 Metasploitable 2

O Metasploitable 2 é uma máquina virtual intencionalmente vulnerável, desenvolvida para fins educacionais.

Possui serviços e configurações que permitem estudar diferentes tipos de vulnerabilidades em um ambiente controlado.

No contexto deste projeto, seu papel é fornecer um alvo de laboratório para compreender como serviços de rede podem apresentar fragilidades de configuração e autenticação.

Por ser intencionalmente vulnerável, não deve ser disponibilizado diretamente na internet ou conectado a redes corporativas de produção.

## 4.3 DVWA

O Damn Vulnerable Web Application (DVWA) é uma aplicação web desenvolvida para estudos de segurança.

Permite explorar diferentes categorias de vulnerabilidades em aplicações web, incluindo cenários relacionados à autenticação e ao gerenciamento de sessões.

No treinamento, o DVWA aparece como ambiente para compreender como formulários de login podem ser avaliados e como aplicações podem estar vulneráveis a tentativas automatizadas.

## 4.4 VirtualBox e isolamento de rede

O Oracle VirtualBox permite executar máquinas virtuais em um computador físico, facilitando a criação de ambientes de laboratório.

Uma configuração importante nesse tipo de atividade é o uso de redes isoladas, como Host-only.

Nesse modo, as máquinas virtuais podem se comunicar com o computador hospedeiro e entre si, sem depender de exposição direta à rede externa.

A escolha do modo de rede deve considerar o objetivo do laboratório:

- **NAT:** permite que a máquina virtual utilize a conexão de rede do computador hospedeiro.
- **Bridge:** conecta a máquina virtual diretamente à rede física, tornando-a visível como outro dispositivo da rede.
- **Host-only:** cria uma rede privada de comunicação entre o hospedeiro e as máquinas virtuais.
- **Internal Network:** permite comunicação entre máquinas virtuais conectadas à mesma rede interna, sem acesso direto ao hospedeiro.

Para laboratórios com máquinas intencionalmente vulneráveis, o isolamento é uma medida fundamental.

## 4.5 Metodologia de testes

Antes de executar qualquer teste de autenticação, é importante definir alguns critérios:

**1. Definição do escopo**

Identificar quais máquinas, serviços, aplicações e contas fazem parte da avaliação. Os testes devem ser limitados aos ativos autorizados.

**2. Preparação do ambiente**

Verificar a conectividade entre as máquinas, os serviços disponíveis e as configurações de isolamento da rede.

**3. Escolha da ferramenta**

Selecionar a ferramenta de acordo com o serviço e o mecanismo de autenticação avaliado.

**4. Execução controlada**

Definir limites para as tentativas, utilizar credenciais de laboratório e evitar atividades que possam comprometer a disponibilidade do ambiente.

**5. Análise dos resultados**

Avaliar as respostas dos serviços, os registros de autenticação e os comportamentos observados durante os testes.

**6. Recomendações**

Documentar as fragilidades identificadas e propor medidas de correção, prevenção e monitoramento.

## 4.6 Cuidados durante os testes

Alguns cuidados são importantes para evitar impactos indesejados:

- Não realizar testes contra sistemas sem autorização.
- Utilizar contas e senhas fictícias em ambientes de laboratório.
- Evitar conectar máquinas vulneráveis diretamente à internet.
- Restringir o acesso aos serviços utilizados nos testes.
- Manter limites de tentativas para evitar bloqueios de contas ou indisponibilidade.
- Registrar as atividades realizadas e seus resultados.
- Restaurar snapshots ou cópias de segurança quando necessário.

## Considerações

Ambientes de laboratório são importantes para desenvolver conhecimentos técnicos e compreender o funcionamento das ferramentas utilizadas em segurança ofensiva.

Entretanto, a aplicação desses conhecimentos em ambientes corporativos exige planejamento, autorização e avaliação dos possíveis impactos.

Na perspectiva de Blue Team, compreender como os testes são realizados também permite melhorar os mecanismos de monitoramento, identificar fragilidades e validar a eficácia dos controles de segurança.
