Desafios da Segurança da Nuvem 

* Acesso indevido a dados sensiveis.
* Vazamento causados por configurações incorretas
* Ataques interfaces e APIs
* Responsabilidade compartilhadas

Tipos de Criptografia na Nuvem 

* Criptografia em repouso: Protege dados amazenados --> Banco de dados, Backups e discos

* Criptografia em transito: Protege dados que estão sendo transmitidos entre servidores, dispositivos e aplicações. --> Dados transmitidos entre servidores para outro dispositivos.

* Criptoggrafia em uso: (Confidencial computing). Protege dados enquanto estão sendo processados (Ainda emergentes). --> Dados que ainda estão sendo processados (Emegerntes)

Gerenciamento de chaves criptograficas

* Gerenciamento pelo provedor de nuvem
* Gerenciamento pelo cliente
* Hibrido
* Atenção ferramentas uteis: AWS KMS, Azure Key Vault e Google Cloud KMS.

O que é TLS: è um protocolo que protege a comunicação via internet.

Consolidando o Aprendizado

* Papel fundamental da Criptografia 
* Conseitos basicos de segurança da informação
* Aplicação da Criptografia
* Criptografia na computação em nuvem
* Seguraça do protocolo TLS

Recapitulando: Assinatura Digital

* Subsitui a assinatura manuscrita com segurança;
* Baseada em criptografia assimetrica;
* Garante autenticidade, integridade e não repudio

Como funciona ?

Passo 1: Geração de hash do documento
Passo 2: Criptigrafia com chave privada do emissor
passo 3: Validação com chave publica do receptor.

Regras Essenciais de Segurança
                                                                             Valido
Mensagem --> Chave Privada --> Hash + Assinatura Digital --> Chave Publica /
                                                                           \ não valido 

Sistemas de Criptografia 

Windows Pro --> Bitlocker --> Ativar de Forma Manual
MacOs --> Device Ecruption --> Condicional
Ubuntu --> Luks --> Durante a Instalação

O que é Autenticação Comportamental ?

* Os padrões de comportamentos unicos usuario são analisados
* Baseia-se no uso da inteligencia artificial e do aprendizado de maquina(Machine Learning)
  * Exemplo: Padrões de digitação, forma de segurar o celular, deslocamento geografico, tom da fala ou espressoes faciais

O Conseito na Pratica

1 - Captira continua de dados uso
2- Criação de um perfil comportamental 
3 - Detecção e bloqueio de desvio de padrão

* Sistemas modernos possuem recursos de autenticação para identificar fraudes e ações suspeitas que possam afetar a segurança da informação.

Beneficios: Autenticação Comportamental

Autenticação tras beneficios para ambientes corporativos e dificulta ataques.

Tipos de ataques

* Engenharia Social 
* Phishing
* Roubo de credenciais

Usuario

* Verificação Automatica
* Transparente para o usuario
* Sem necessidade de memorização
* Redução de complexidade

Limitações e Consideração Eticas

* Requer analise de grande volume de dados;
* Podem ocorrer falsos positivos em relação ao comportamento do usuario
* Funciona melhor com a combinação de metodos de autenticação (MFA - Multi- factor authentication)

Impactos dos Falsos Positivos e Falsos Negativos

Falso Positivo

* Frustração do usuario
* Perda de tempo de verificação
* Custo operacional extra 
* Desconfiança no sistema

Falso Negativo

* Violação de segurança 
* Perdas Financeiras
* Danos á reputação
* Riscos legais 

Certificados Digitais em Sistemas Automatizados

Pilares Fundamentais e Criptografia Moderna

* Gerenciamento de chaves:
   * Geração;
   * Distribuição;
   * Armazenamento;
   * Rotação;
   * Revogação.
* Protocolos de Criptograficos:
   * Definição;
   * Função;
   * Principais protocolos:
       * SSL/TLS (Secure Sockets Layer / Transport Layer Security)
       * IPSEC;
       * Kerberos.
       * SSH (Secure Shell)

Certificados Digitais 

* Representam uma identidade eletronica segura.
* Aplicação e uso: Sistemas, servidores, APIs e dispositivos
* Ajudam a evitar acessos não autorizados e garantem integridade.

Como São Usados a Automatização ?

Sistemas são cada vez mais capazes de realizar tarefas sem interação, mas a segurança dos dados ainda é um fator critico.

* Protocolos HTTPS / APIs Com TLS
* Sistemas RPA (Robotic Process Automation)
* ETL ( Extract, Transform, Load)
* Scripts automatizados.
* Dispositivos IoT (Internet das coisas)
* Assinatura de codigo e atualizações.
* Conexões entre microsserviços

Consolidando Aprendizado

* Papel fundamental da Criptografia

R: A criptografia é a ciência e arte de proteger informações transformando dados legíveis (texto claro) em códigos ilegíveis (texto cifrado). Ela atua como um pilar essencial da segurança da informação e baseia-se em quatro pilares fundamentais: Confidencialidade, Integridade, Autenticidade e Irretrabilidade.

* Conseitos basicos da segurança 
R: A Segurança da Informação protege os dados contra acessos não autorizados, perdas ou alterações

* Aplicação da criptografia.
R: utiliza fórmulas matemáticas para codificar informações, tornando-as ilegíveis sem a chave correta. Ela garante a confidencialidade, integridade, autenticidade e o não repúdio dos dados, protegendo informações em trânsito (redes), em repouso (armazenamento) e em uso (processamento

* Criptografia na computação em nuvem 
R: é o processo de codificar dados em um formato ilegível (texto cifrado) antes de armazená-los ou transmiti-los. Isso garante que, mesmo em caso de interceptação ou violação do servidor remoto, as informações sigilosas permaneçam protegidas e só possam ser acessadas por quem possuir a chave de descriptografia correta

* Segurança do protocolo TLS
R:  a principal tecnologia criptográfica utilizada para garantir a segurança em redes de computadores, protegendo a comunicação de ponta a ponta contra interceptações. O ciclo de comunicação do TLS baseia-se em um processo chamado Handshake (aperto de mãos), onde o cliente e o servidor concordam com os parâmetros de segurança, Negociação; Troca de Chaves e Autenticação; Sessão Segura

* Chaves Criptográficas de Software
Em programação e redes, são os códigos criptográficos usados para embaralhar e desembaralhar dados:

Chaves Simétricas: Utilizam a mesma chave tanto para criptografar quanto para descriptografar os dados. Exigem envio seguro da chave.

Chaves Assimétricas (Pública e Privada): Utilizam um par de chaves. A chave pública é distribuída para quem quiser enviar dados, e a chave privada deve ser guardada em segredo para decifrar a informação. Exemplos de algoritmos incluem RSA e Diffie-Hellman.

Chaves SSH: Usadas no ambiente de TI para autenticar servidores e permitir acesso remoto seguro via linha de comando.

Hacking Ètico e Engenharia Social

Recapitulando: Hacking Etico

* Identificação e controle de falhas
* Busca por proteção dos sistemas e dados
* Não Configura invasão
* Realiza a analise de forma legal mediante autorização

Perfis: Classificação de Hackers Eticos

Pentesters: Identificam e testam vulnerabilidades e falhas visando a correção antes que um ataque ocorra.

Bug Hunters: São Focados e caçam vulnerablidades em troca de recompensas

Red Teams: Simulam ataques em ambientes reais para treinar a defesa e suas habilidades.

CERTIFICAÇÕES

* CompTIA S+ (2.000 Reais)
* CEH = Certified Ethical Hacker ( 5.000 Reais)
* OSCP = Offiensive Security Certified Professional (7.000 Reais)

Hackers Eticos e o Ecossistema de Segurança da Informação

O que é Segurança Ofensiva ?

* Apenas defender o perimetro de rede não é mais o suficiente
* Profissionais precisam pensar no mesmo contexto do atacante
* A simulação de ataque evita que brechas sejam exploradas

A Defesa

RED TEAM: Realiza ataques simulados
BLUE TEAM: Defende contra ataques 
PURPLE TEAM:  Integra as equipes vermelha e azul

Inteligencia de Ameaças ( Threat Intelligence)

* Coleta e analise de dados sobre atacantes reais
* Previsão de ataques com base em padrões 
* Integração com testes ofensivos

O que Fazer Quando o Ataque Acontecer ?

Detecção --> Contenção --> Erradicação --> Recuperação --> Aprendidas

Ferramentas

* Cobalt Strinle (RED): Permite realizar simulação de ataques avançados
* Emipere: Promove ataques pós-exploração executados no powershell
* BloodHound: Facilita o mapeamento de relacionamento em AD (Ative Directory)

Desafios da Segurança da Informação

* Sistemas na Nuvem;
* Falhas em integração;
* Shadow IT: Serviços não autorizados.

Testes Continuos e Automatizados

* Testes unicos são insuficientes
* Pentest continuo oferece maior eficiencia
* O processo de varredura constante de vulnerabilidades é essencial

1 - Pentera é uma plataforma de Automated Security Validation. Seu foco principal é executar, de forma continua e automatizada, atividades semelhantes as de um atacante real

2- A Defectify é uma plataforma voltada para a aqualidade e a segurança de codigo, com grande uso de IA generativa e automação.

3 - ImmuniWeb é uma plataforma completa de Application Segurity Testing e Attack Surface Management amplamente reconhecida po certificações e cobertura global (ISO, GDPR, PCI etc)

Nmap e Wire Shark

Nmap (Network Mapper): Explora diversos aspectos da segurança de redes:

* Descoberta de computadores e serviços acessiveis 
* Identificação de dispositivos intermediarios que podem servir como ponte para ataques
* Identificação de sistemas operacionais 
* Detecção de versões de software

WireShark: é um analisador de trafego utilizado para inspeção, diagnostico e auditoria de comunicação em redes. Captura pacotes em tempo real e permite visualizar, em detalhes, o conteudo e o comportamento das comunicações entre dispositivos.































