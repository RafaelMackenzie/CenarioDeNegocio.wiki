![Capturar](https://github.com/RafaelMackenzie/CenarioDeNegocio/assets/117112946/a1ee8bc1-b5bb-48b1-8099-8ba60af15e86)

Acima está o diagrama de componentes realizados, com a razão simplificada de cada conexão explicada na imagem.

O ponto inicial do diagrama é o Banco de Dados, responsável por armazenar todas as informações do sistema, estas informações são alimentadas para os componentes:
- Sistemas, responsável por "montar" cada sistema para então alimentar aos outros componentes.
- Favoritos, responsável por associar as informações do sistema com as informações de usuários para determinar quem favoritou quais sistemas.
- Autenticação, responsável por armazenar as credenciais de usuários, tanto para realizar o cadastro quanto para confirmar as credenciais durante login.

Estes componentes então alimentam as informações formatadas para os outros sistemas, o componente Sistemas alimenta os componentes Pesquisa e Conexões com um objeto Sistema formatado, já o componente Autenticação simplesmente retorna uma confirmação que o usuário correto está autenticado para a realização de pagamentos, saques ou quaisquer outras ações relacionadas a monetização.