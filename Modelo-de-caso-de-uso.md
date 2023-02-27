**1. Identificar casos de uso de negócio por ator (cumprir metas do usuário);**

Desenvolvedor: Cadastrar sistema, Monetizar sistema, Conectar sistema.
Usuário: Pesquisar sistema, Utilizar sistema.
Ambos: Realizar Registro de conta/Login.

**2. Descrever os casos de uso de forma resumida;**

Cadastrar sistema: O desenvolvedor cria uma página para seu sistema com um título, descrição e link/código fonte. 
Monetizar sistema: O desenvolvedor adiciona um custo de uso, sendo por uso, pagamento por um período ou um custo único.
Conectar sistema: O desenvolvedor adiciona uma conexão com outro sistema, sendo um outro sistema próprio ou um de outro desenvolvedor, com permissão.

Pesquisar sistema: O usuário acessa uma página de pesquisa aonde filtros de busca podem ser adicionados, e então seleciona um sistema.
Utilizar sistema: O usuário, após o pagamento caso seja necessário, utiliza o sistema de forma interna ou recebe o link de acesso.

**3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;**

Cadastrar sistema:

O desenvolvedor realiza login na plataforma e seleciona a página de cadastro de sistemas.

O desenvolvedor insere um título e descrição para seu sistema, além de selecionar Tags relevantes (Como "Arte" ou "Texto").

O desenvolvedor escolhe se seu sistema será armazenado de forma interna ou se será armazenado em um serviço externo.

Caso interno, o desenvolvedor fará o upload do sistema, este sistema deverá possuir o funcionamento e interface própria, utilizando os recursos do nosso serviço para geraçao, isso irá gerar uma taxa de comissão ao desenvolvedor cada vez que o sistema é utilizado.

Caso externo, o desenvolvedor irá fornecer um link de acesso ao seu sistema.

Após confirmar as informações e publicar, o sistema passará por um período de verificação aonde um agente de nosso sistema irá confirmar que o sistema é funcional e não possui Malware.

Após a verificação, o desenvolvedor receberá uma notificação que seu sistema está no ar.

**4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.**

![diagrama](https://user-images.githubusercontent.com/117112946/221704114-e0c9a2c6-8576-4236-9f17-81ba59552868.png)