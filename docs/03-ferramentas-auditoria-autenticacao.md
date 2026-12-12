# 3. Ferramentas para auditoria de autenticação

Durante os estudos de segurança ofensiva, tive contato com diferentes ferramentas utilizadas para avaliar mecanismos de autenticação, testar credenciais e identificar possíveis fragilidades em ambientes controlados.

Embora algumas tenham funcionalidades semelhantes, cada ferramenta possui características e finalidades próprias. Conhecer essas diferenças ajuda a escolher a ferramenta adequada para cada cenário.

## 3.1 Medusa

O Medusa é uma ferramenta utilizada para testar a segurança de mecanismos de autenticação em diferentes serviços de rede.

Permite avaliar a resistência de serviços a tentativas de autenticação utilizando listas de usuários e senhas. É uma das ferramentas abordadas no treinamento da DIO para estudar ataques de força bruta.

Seu uso em auditorias deve ocorrer somente em ambientes autorizados, com escopo e limites previamente definidos.

## 3.2 Hydra

O Hydra, também conhecido como THC-Hydra, é uma ferramenta bastante conhecida para testes de autenticação em serviços de rede.

Possui suporte a diferentes protocolos e permite avaliar a resistência de mecanismos de login a tentativas automatizadas.

Medusa e Hydra possuem propostas semelhantes, mas apresentam diferenças de implementação, opções e suporte a serviços. A escolha depende do ambiente e do objetivo da avaliação.

## 3.3 Ncrack

O Ncrack é uma ferramenta desenvolvida para realizar auditorias de autenticação em serviços de rede.

É voltado principalmente à avaliação de serviços como SSH, FTP, RDP e outros protocolos suportados.

Seu objetivo é identificar fragilidades nos mecanismos de autenticação, permitindo avaliar se as políticas de acesso estão adequadamente configuradas.

Durante o treinamento, acompanhei as aulas sobre a ferramenta e seus recursos.

## 3.4 John the Ripper

O John the Ripper possui uma finalidade diferente das ferramentas anteriores.

É utilizado principalmente para auditoria de senhas a partir de hashes. Em vez de realizar tentativas de login diretamente em um serviço, trabalha com hashes obtidos de forma autorizada, tentando identificar as senhas correspondentes.

É uma ferramenta importante para avaliar a qualidade das senhas armazenadas e verificar se os mecanismos de proteção utilizados são adequados.

Um ponto importante é compreender que hashes não são senhas criptografadas. São resultados de funções de hash, e a segurança depende também de fatores como algoritmo utilizado, salt e custo computacional.

## 3.5 WPScan

O WPScan é uma ferramenta voltada à avaliação de segurança de sites desenvolvidos com WordPress.

Permite identificar informações sobre a instalação, componentes, temas, plugins e possíveis vulnerabilidades conhecidas.

Também possui funcionalidades relacionadas à avaliação de autenticação, mas sua finalidade é mais ampla do que simplesmente testar senhas.

É importante considerar a versão dos componentes e as vulnerabilidades identificadas durante uma avaliação, sempre respeitando o escopo autorizado.

## 3.6 Patator

O Patator é uma ferramenta modular para testes de segurança, incluindo avaliações de autenticação em diferentes serviços.

Sua arquitetura permite trabalhar com diferentes módulos, tornando possível adaptar os testes conforme o protocolo e o cenário analisado.

É uma alternativa para avaliações que exigem maior flexibilidade na definição dos parâmetros de teste.

## 3.7 Comparação entre as ferramentas

| Ferramenta | Principal finalidade |
|---|---|
| Medusa | Testes de autenticação em serviços de rede. |
| Hydra | Testes de autenticação em diferentes protocolos. |
| Ncrack | Auditoria de autenticação em serviços de rede. |
| John the Ripper | Auditoria de senhas a partir de hashes. |
| WPScan | Avaliação de segurança de aplicações WordPress. |
| Patator | Testes modulares de autenticação e outros serviços. |

## 3.8 Relação com atividades de Blue Team

Embora essas ferramentas sejam normalmente associadas a testes de segurança ofensiva, o conhecimento sobre seu funcionamento também é importante para profissionais de defesa.

Compreender como as tentativas automatizadas são realizadas ajuda a identificar comportamentos suspeitos nos logs, avaliar mecanismos de proteção e propor melhorias nas políticas de autenticação.

Em atividades de Blue Team, ferramentas de reconhecimento e análise também podem complementar esse trabalho. O Nmap, por exemplo, pode ser utilizado para identificar serviços e portas disponíveis em um ambiente autorizado. Já o cURL permite realizar requisições HTTP e analisar respostas de aplicações web.

Essas ferramentas possuem objetivos diferentes das ferramentas de auditoria de senhas, mas podem contribuir para uma avaliação mais completa da exposição de serviços.

## Considerações

Não existe uma única ferramenta adequada para todos os cenários. A escolha depende do serviço avaliado, do tipo de autenticação utilizado e do objetivo do teste.

Mais importante do que conhecer comandos é compreender o que cada ferramenta faz, quais informações pode fornecer e como seus resultados podem contribuir para a melhoria da segurança do ambiente.
