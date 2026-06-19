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












































