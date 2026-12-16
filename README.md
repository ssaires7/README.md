README.md

# DESAFIO MEDUSA - DIO 2026 🚀

## Objetivo

Este laboratório teve como objetivo estudar ataques de força bruta utilizando o Kali Linux e a ferramenta Medusa em um ambiente controlado, explorando serviços vulneráveis disponibilizados pelo Metasploitable 2 e DVWA.

Um ataque de força bruta é uma técnica de invasão baseada em tentativa e erro, na qual um invasor ou programa automatizado testa várias combinações de senhas, nomes de usuário, chaves de criptografia ou URLs ocultas até encontrar a correta. É um método simples, mas muito comum para acessar contas, servidores, arquivos protegidos e sistemas.

## Ambiente Utilizado com Kali Linux e Metasploitable 2

<img width="1913" height="1072" alt="Desafio - Configuracao de duas Vms Kali Lunux e Metalploitable" src="https://github.com/user-attachments/assets/59402cd8-d8c9-4f2a-9538-d82c7944fe51" />

VM 1 - Kali Linux
VM 2 - Metasploitable 2
Aplicação Web - DVWA
Virtualização - VirtualBox
Rede - Host-Only

## Criação de Wordlists

Primeira coisa para automatizar o ataque, vamos fornecer ao Medusa dois arquivos, um com os nomes de usuários possíveis e outro com as senhas comuns. 
Esses arquivos com os usuários e senhas possíveis são chamados de Word lists. Eles são simples arquivos .txt, onde cada linha vai representar uma tentativa.

<img width="619" height="137" alt="image" src="https://github.com/user-attachments/assets/520b865b-e7e4-4f7c-8b6c-5cad5796fab4" />

## Wordlists utilizadas

<img width="504" height="186" alt="image" src="https://github.com/user-attachments/assets/80290363-f407-4978-b337-35df14821a1c" />

### Senhas

<img width="470" height="228" alt="image" src="https://github.com/user-attachments/assets/009721ef-185b-4c45-8d5e-599285a576bf" />


### Simulação

Realizei uma simulação de força bruta usando medusa, diretamente ao FTP, explorei como um atacante vai conseguir identificar um serviço exposto e ele pode mapear características, elaborar listas de usuários, senhas para automatizar esse processo de acesso. Um simples serviço de FTP aberto pode ser um ponto de entrada pro atacante e daí o céu é o limite.
Credenciais fracas também, como MSF para mesmo valor de usuário e para senha, são umas das falhas mais exploradas. 
Ferramentas como medusa disponíveis em qualquer distribuição do Kali Linux facilitam essa automatização de ataques. E o atacante, ele não precisa necessariamente de um acesso privilegiado, nem de um conhecimento avançado para executar esse tipo de ofensiva.

E como se proteger na prática? Primeira coisa é desativar serviços desnecessários. Então, se o FTP não é necessário, ele não deve estar ativo. E utilizar protocolos mais modernos, como o  SFTP ou S SCP com autenticação forte. Utilizar sempre senhas fortes e políticas de bloqueio. Então, as senhas elas devem ser longas, imprevisíveis e alteradas periodicamente. Bloqueios por números de tentativas também evitam ataques de força bruta se você estiver trabalhando a nível de administrador. Manter esses serviços sempre atualizados e validados. Usem autenticação multifator, porque ainda que a primeira senha seja descoberta o segundo fator ele impede. 
As auditorias periódicas, elas também são muito importante, e monitorar e alertar, diante de qualquer tentativa repetida da autenticação, ela deve gerar um alerta para a equipe de segurança. 

## Comando Medusa
medusa -h 192.168.56.20 -U usuarios.txt -P senhas.txt -M ftp

Medusa é uma ferramenta de auditoria de autenticação de rede, modular e paralela, projetada para avaliar a resistência de serviços que utilizam login e senha. Ela é bastante conhecida no Kali Linux e em distribuições voltadas para testes de segurança.

<img width="613" height="68" alt="image" src="https://github.com/user-attachments/assets/c13a6b89-21f3-4c30-b571-710c651c9819" />

## Resultado

Foi identificado o seguinte acesso válido:

Login: msfadmin
Password: msfadmin


<img width="907" height="667" alt="image" src="https://github.com/user-attachments/assets/647159ce-07bd-4147-9135-78913f39fec2" />

## Validação

Login realizado com sucesso via FTP.

## Ataques de força bruta em formulários de login web - DVWA

No navegador Mozila:

htpp192.168.56.101/dvwa/login.php


<img width="897" height="666" alt="image" src="https://github.com/user-attachments/assets/cbe9f89e-92ba-48ac-975b-44cf55c8ac3a" />

A ideia é verificar como o atacante automatiza tentativas de login em massa, simulando o preenchimento de formulário com múltiplas combinações de usuários e senhas. Esse tipo de ataque, é extremamente comum e se não for mitigado, ele pode levar ao comprometimento total do sistema, especialmente se o painel acessado for de administração, gerenciamento de banco de dados ou controle de infraestrutura. 

Ao simular através do D Vulnarable web, que é o DVWA, ele basicamente vai rodar em um servidor com mesmo IP que testamos anteriormente.
Esse sistema vai expor, apresentar um formulário web típico, onde o usuário vai digitar o login e a senha. Só que a gente vai fazer mais que isso, nós vamos entender como esse formulário se comporta tecnicamente por trás do navegador. Vamos também automatizar as tentativas de login utilizando a ferramenta Medusa, que vai simular essas interações. Vamos descobrir se alguma das credenciais que vamos utilizar é fraca, se o sistema possui algumas credenciais fracas.

<img width="1904" height="1005" alt="image" src="https://github.com/user-attachments/assets/d3c1c332-bd2d-4e7e-917f-9a3995ac7ee9" />

<img width="1919" height="502" alt="image" src="https://github.com/user-attachments/assets/a765314c-eb17-4ed0-bc67-80ccf7cbb243" />

Ele retorna mostrando a falha. Significa que o navegador registra a tentativa. Indo na primeira requisição e em request, para ver um pouco mais. Esse formulário vai ser enviado para o beck end, que vai processar os dados e vai retornar se o login foi bem sucedido ou não. Clicando na aba network, Vemos o conteúdo enviado.

## Utilizando o Medusa para simular combinações de acesso

<img width="505" height="93" alt="image" src="https://github.com/user-attachments/assets/3e7bc9bc-aca7-4968-84d0-1ce64ce82a46" />

medusa -h 192.168.56.101  é o endereço do nosso alvo;
-U users.txt  ta informando o arquivo com os nomes do usuário;
-P pass.txt  vai informar o arquivo com as senhas; 
-M http \  vai indicar que o módulo http ele vasi ser usado, ou seja, vamos interagir com aplicações web;
-m PAGE: '/dvwa/login.php' \  vai informar o caminho do formulário de login do servidor;
-m FORM: 'username=^USER^&password=^PASS^Login=Login' \    vai ser o corpo da requisição. Então o medusa vai substituir o user e o password, por cada linha do arquivo;

-m 'FAIL=Login failed' -t 6 que diz ao medusa qual é a resposta esperada para tentativas de falha. Então se o servidor não retornar com essa frase, o medusa assume que o login foi bem-sucedido. 
O -t 6 que usa seis conexões simultâneas para acelerar o processo. 

É importante que os parâmetros que estão ali concatenando estejam em aspas simples. Se não o shell vai interpretar como separador de comando.

<img width="1122" height="906" alt="image" src="https://github.com/user-attachments/assets/314e4213-8c72-4510-8054-63a1bd57955d" />

### SUCCESS
Significa que o acesso é completo, inclusive ao painel administrativo, ao banco de dados ou até mesmo a sistemas de arquivo. Então poderia ser um problema bem grande.


Nem todo formulário é tão simples quanto parece, alguns vão implementar mecanismos de proteção, como por exemplo token CSRF, que inclusive quem utiliza o framework Python, o Framework Jungle, que utiliza Python, ele já vem com uma série de bibliotecas e coisas que são obrigatórias de implementar quando você está utilizando formulário, para garantir que ele não seja vulnerável a CSRF.
Mas não são todos os sistemas que possuem já essa obrigação de importar bibliotecas que vão tratar isso.
Valores únicos por sessão inseridos nos formulários para prevenir ataques automatizados. Alguns sites também já possuem cookies obrigatórios, onde o login sói vai funcionar se a requisição tiver cookies válidos e captcha, eles impedem a automação por exigir essa interação.

## Password Spraying em SMB
## Enumeração de usuários

Esses dois conceitos de descobrir usuários e depois testar senhas comuns de forma intuitiva são muito importantes em campanhas de intrusão reais feitas por grupos especializados. É o que a as pessoas usam para exploitar, e testar.
E o que foi simulado aqui é o que realmente acontece em ataques contra redes corporativas, contra ambientes de escritórios, servidores de arquivos e até mesmo infraestruturas super críticas de grandes empresas, médio e pequeno porte. 

Mas o que é serviço SMB? SMB significa SERVER MESSAGE BLOCK. É um protocolo da rede da Microsoft utilizado para compartilhar arquivos, pastas, impressoras, também para realizar autenticação de usuários e também para comunicação entre máquinas Windows e também Linux via samba. A gente pode pensar no SDMB como uma porta de entrada para compartilhar recursos em redes internas. Se estiver mal configurado ou exposto a internet, vira um ponto crítico de vulnerabilidade, como a gente já vem explorando aqui ao longo do curso. 
O nosso laboratório, ele já usa o Metasploitable 2 e roda samba, porque a gente ta utilizando aqui todo esse contexto que a gente já preparou do nosso ambiente controlado. 
A implementação vai ser open source do SMB para Linux.

Agora vamos simular uma situação em que você conseguiu acesso a uma máquina, aliás uma rede interna por phishing, acesso físico ou mesmo por vetor e  descobriu um servidor SMB ativo. O nosso próximo passo, é descobrir os usuários existentes no sistema e testar senhas fracas em todos eles, discretamente, sem bloquear nenhuma conta. 

Quando a gente realiza um ataque de brute force, testando para o mesmo usuário a mesma senha, a maioria dos sistemas eles já contém mecanismos para bloquear esse tipo de problema. Mas o que vamos tentar é descobrir usuários existentes e testando senhas em diferentes usuários. Então a não vamos ter aquele problema(na verdade solução) antigo que muitos sistemas já se preparam. 
Vamos tentar fazer isso através do Password Spraying. 
Spraying é uma técnica furtiva de ataque às senhas. Então, ao invés de testar muitas senhas para um único usuário, o que levaria ao bloqueio de tentativas, a gente vai testar uma senha comum para muitos usuários diferentes. Então, no geral a gente tenta 123456 para todos os usuários válidos. Vamos esperar um tempo e depois tentar outra senha, por ex. welcome123 e assim, por diante. 
Essa técnica é usada por apts, handsware gangs, bootnets automatizados e etc. Muitas pessoas aí , e grupos mal intencionados utilizam esse tipo de técnica. O grande problema dele é que é um ataque silencioso. Ele é extremamente difícil de ser detectado e é muito eficaz se nossos usuários colocarem senhas fracas.  

<img width="495" height="39" alt="image" src="https://github.com/user-attachments/assets/8ed423ef-f530-4970-ae04-d26ea19a5464" />

	• Enum4linux  é a ferramenta principal.

	• O parametro -a vai ativar todas as técnicas possíveis de enumeração.
 
	• Depois 192.168.56.10 é o IP do nosso alvo do Metasploitable2

	• tee enum4_output.txt  que vai servir para gravar a saída do comando em um arquivo que a gente ta chamando ali de enum4_output.txt

Ele traz uma série de informações, depois de rodar esse comando. A gente pode abrir o comando com:  less enum4_output.txt

<img width="400" height="39" alt="image" src="https://github.com/user-attachments/assets/fcb62d88-6ebb-4e59-9130-988791f4dd05" />

Com isso conseguimos ter acesso ao arquivo e navegar com esse comando. 
Tem várias informações como comentários, type, shared name, work group

<img width="881" height="658" alt="image" src="https://github.com/user-attachments/assets/431b628b-dedb-41ab-85e6-132c192bf270" />

<img width="934" height="856" alt="image" src="https://github.com/user-attachments/assets/c9bace4d-bc5b-4759-8da9-f80ad83d5ac1" />

Sabemos quem são os alvos, nós temos aqui os nomes: nobody, proxy, syslog, user, news, root, daemon, ssh ......

Essa é a base do nosso ataque. A gente sabe agora quem são os alvos em um ambiente real. Essa enumeração, por exemplo, poderia vir de vazamento de dados anteriores, listas de e-mails corporativos, scripts de reconhecimento de fontes públicas, enfim, vazamento ( que é sempre o maior problema). 


A próxima etapa a gente vai criar uma word list de usuários. Nós criamos o nosso arquivo de alvos. 

### Lista de usuários e senhas

<img width="589" height="85" alt="image" src="https://github.com/user-attachments/assets/ee1d16fd-d925-4e46-98e0-33682c1a9121" />

Criando essas listas, esse arquivo aqui, smb_users.txt, vai ser o que vai alimentar a nossa ferramenta de ataque. Assim como casos reais, quanto mais certeiro for o levantamento de nomes, menor vai ser o ruído e maior vai ser a chance de sucesso, e menor a chance de ser detectado. 

<img width="627" height="37" alt="image" src="https://github.com/user-attachments/assets/08aff50d-14f5-47bf-aa62-ef9ea1d85b02" />

Na word list de senhas, entra o conceito, que é password spray. Ao contrário do Brute Force, que vai tentar muitas senhas em um só usuário, o password Spring por outro lado, vai testar poucas senhas, mas em muitos usuários. Fica mais difícil de detectar porque a maioria dos sistemas de segurança, vai disparar alertas apenas quando após várias tentativas.

<img width="704" height="38" alt="image" src="https://github.com/user-attachments/assets/28e75260-f613-4def-bd39-5d68a1a1f438" />

• -h 192.168.56.101  é o IP do nosso alvo
• -U smb_users.txt é a nossa lista de usuários descoberta na enumeração
• -P senhas_spray.txt é a nossa lista de senhas fracas
• -M smbnt é um módulo específico para ataques via SMB
• -t 2  é uma das duas trades simultâneas, ou seja, vai simular dois usuários testando senhas
• -T50 significa até 50 hosts em paralelo, é irrelevante no nosso laboratório, mas essencial em redes reais. 

Esse ataque vai fazer no total, três usuários  por quatro senhas, ou seja 12 tentativas de login com um delay de 5 segundos entre as tentativas

<img width="843" height="507" alt="image" src="https://github.com/user-attachments/assets/91eb566b-e284-41b5-8f67-2a3e2eb538e3" />

No momento em que ele da ACCOUNT FOUND significa que confirma o ataque, que deu certo. O usuário msfadmin tem acesso real ao sistema, inclusive ao compartilhamento administrativo, reservado para administradores. 

## Testando o acesso utilizando SMBCLIENT

Para verificar se realmente ele vai ter acesso como administrador usando esse username

<img width="379" height="70" alt="image" src="https://github.com/user-attachments/assets/3f2bda4f-dc3e-4540-af35-6b7e72e2d997" />

senha msfadmin    Ok sucesso

<img width="759" height="343" alt="image" src="https://github.com/user-attachments/assets/0139d1c5-a2e4-4bd3-bfd0-abdab6c2cbc3" />


Aqui podemos ver que a conta funciona e que inclusive poderia baixar arquivos, subir payloads ou navegar pelo sistema. 
Conseguimos ver que nenhum código malicioso foi usado, não precisamos de um grande  background técnico para efetuar esse ataque. Nenhuma vulnerabilidade de software foi explorada. Nesse caso aqui, tudo que foi feito é obter informações publicamente acessíveis, como a enumeração SMB. A gente testou senhas fracas, que milhões de usuários ainda usam. E usamos ferramentas simples e silenciosas como Medusa, que é gratuita. Esse tipo de ataque, por mais simples que possa parecer, ele ocorre o tempo todo. Por ser discreto, ele é rápido e bastante eficaz. Diante disso pensamos que não adianta investir milhões em firewalls, se a senha do diretor de TI ainda for 123456. 

E para proteção sempre lembrar que, a primeira ação é autenticação multifator, pois mesmo que o invasor acerte o login e a senha, ele não vai ter acesso ao segundo fator. Para isso, ele vai precisar usar outro conjunto de técnicas, e aí é bastante trabalho. O que significa tempo para nosso sistema reagir, tempo para o pessoal identificar que está acontecendo algum problema. Então, importante sempre colocar o segundo fator, senhas fortes e expiradas regularmente. Pois senhas fracas não é bobagem!
Bloqueio de IP após múltiplas tentativas de login, é o básico, a maioria dos sistemas já tem, mas ainda tem sistemas que não fazem isso. 
Monitoramento inteligente de logs e comportamento. Hoje em dia  já existe uma série de algoritmos de inteligência artificial, modelos supervisionados, não supervisionados que têm sido utilizados para esse monitoramento inteligente. Então, de acordo com o comportamento do sistema, ele consegue ajustar, consegue aprender com base em quando ocorreu um problema para não repetir aquela mesma falha. Então, cabe a nós estar sempre estudando, se aperfeiçoando para aprender um pouco a mais e saber aplicar isso na prática. 
Além disso, segmentação da rede, serviços internos, eles não devem ser expostos abertamente. E mais uma vez lembrando de auditorias regulares com ferramentas como Medusa, pois a mesma ferramenta utilizada para um ataque, pode ser usada para proteger a empresa.

A segurança falha quando o básico é negligenciado. Serviços de SMB, que deveriam ser restritos a redes internas ou desativadas quando não utilizados, muitas vezes eles ainda permanecem ativos, expostos e mal configurados. Para se proteger, as nossas organizações, clientes, eles precisam aplicar controles de segurança no nível estrutural e comportamental. Isso começa desde o bloqueio automático por IP, após múltiplas falhas de autenticação, para dificultar o spray. 

## Limitações do Medusa

Para ataques de Brute Force o medusa é um excelente exemplo de ferramenta tradicional, mega conhecida. Ela funciona de uma forma super simples, ela tenta várias combinações de usuário e senha até encontrar uma que funcione. O medusa não vai pensar, nem analisar o contexto do usuário, ele apenas vai executar então essas ações, que são tentativas repetidas. 

Existem muitas ameaças, cada dia surgem novas e que estão evoluindo, então existem tecnologias ao mesmo tempo mais sofisticadas que usam, por exemplo, automação e inteligência artificial. Então, ao invés de apenas testar senhas, essas soluções analisam o comportamento do usuário, por exemplo, o horário de acesso, a localização, o tipo de dispositivo e o padrão de navegação também. Então se algo foge do comportamento normal, o sistema identifica como suspeito. Além disso, existem tecnologias que conseguem cruzar essas informações com bases de dados. Eles usam bases de dados de credenciais vazadas, para então aprender quais combinações são mais prováveis de funcionar e fazem isso de forma muito mais eficiente e difícil de detectar. 

## Vulnerabilidades Observadas

### FTP

Senhas fracas
Ausência de MFA
Sem bloqueio de tentativas

### DVWA

Falta de CAPTCHA
Falta de Rate Limiting
Falta de MFA

### SMB

Senhas previsíveis
Exposição de usuários

## Recomendações de Mitigação

### Controle de Senhas

Senhas fortes
Políticas de complexidade
Troca periódica

### Controle de Acesso

MFA
Bloqueio por tentativas incorretas
CAPTCHA

### Monitoramento

Logs centralizados
Alertas de login
Auditorias periódicas

## Conclusão

O laboratório permitiu compreender o funcionamento de ataques de força bruta em diferentes serviços e a importância da adoção de mecanismos de proteção como MFA, políticas de senha e bloqueio de tentativas de autenticação.







