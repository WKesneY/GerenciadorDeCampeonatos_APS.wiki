# Casos de Uso Resumidos:
***


## 1. Criar de Conta de Usuário:

* Autor: Usuário;
* Descrição: Ao fornece nome completo, endereço de email, imagem de perfil, nome de usuário e palavra-passe (senha), um usuário tem a capacidade de criar uma conta.

## 2. Editar Perfil de Usuário:

* Autor: Usuário;
* Descrição: Um usuário pode editar seu perfil, podendo alterar endereço de email, imagem de perfil, nome de usuário ou palavra-passe (senha).

## 3. Registrar Resultado da Partida:

* Ator: Administrador;
* Descrição: No termino da partida, será registrado pelo administrador o resultado da partida incluindo seu placar final e momento onde ocorreram as pontuações. 

## 4. Checar Lista de Competições:

* Ator: Usuário;
* Descrição: Um usuário pode ver uma lista resumida de competições disponíveis. Nas listas estarão incluso: nome, descrição, quantidade de times, e a premiação de cada competição.

# Casos de Uso Informais:

# Casos de Uso Completos:

* ## Filtrar Times para o Cadastro de Campeonato
Escopo: Sistema de Gerenciamento de Campeonatos

Nível: Objetivo do Usuário

Ator Principal: Usuário Autenticado (Organizador do Campeonato)

* Interessados e Interesses:

Usuário Autenticado: Deseja selecionar os times que participarão do campeonato a ser criado.

* Pré-condições:

O usuário autenticado deve estar logado no sistema.
O sistema deve conter uma lista de times disponíveis para o cadastro no campeonato.

* Garantia de Sucesso:

O usuário autenticado seleciona os times desejados para o campeonato.
A lista de times selecionados é registrada com sucesso para o campeonato.

* Cenário de Sucesso Principal:

O usuário autenticado acessa a página de criação de um novo campeonato.
O sistema lista todos os times disponíveis para o cadastro.
O usuário autenticado utiliza opções de filtragem, como esporte, região geográfica, classificação ou outros critérios, para reduzir a lista de times exibidos.
O usuário autenticado marca os times desejados para o campeonato.
O sistema registra os times selecionados para o campeonato.
O usuário autenticado continua o processo de criação do campeonato, fornecendo outras informações necessárias, como datas, formato e regras.
O campeonato é criado com os times selecionados.

* Extensões:

Se o usuário autenticado não encontrar os times desejados na lista ou os critérios de filtragem não produzirem resultados, o sistema deve informar ao usuário que nenhum time atende aos critérios selecionados.
* Requisitos Especiais:

O sistema deve ser capaz de suportar a filtragem eficiente de times com base em diversos critérios, dependendo das necessidades do usuário organizador do campeonato.
A interface do usuário deve ser intuitiva e amigável, facilitando a seleção e a filtragem dos times.
* Lista de Variantes Tecnológicas e de Dados:

O sistema deve ser capaz de lidar com grandes listas de times e aplicar filtragens eficientes em tempo real.
* Métodos de Entrada e Saída e Formatos de Dados Variáveis:

Entrada: Critérios de filtragem selecionados pelo usuário e seleção dos times desejados.
Saída: Lista dos times selecionados para o campeonato.
* Frequência de Ocorrência:

A frequência de ocorrência deste caso de uso depende da criação de novos campeonatos pelos usuários organizadores. Isso pode acontecer com frequência variável, dependendo da dinâmica do sistema.

## Editar Dados de Time
*Sortear Times para uma Partida
Escopo: Sistema de Gerenciamento de Competição Esportiva

Nível: Objetivo do Usuário

Ator Principal: Administrador

Interessados e Interesses:

Administrador: Deseja realizar o sorteio justo dos times que participarão de uma partida.
Times Participantes: Esperam ser sorteados de maneira justa e aleatória para as partidas.
* Pré-condições:

O administrador deve estar autenticado no sistema.
A partida deve estar agendada e pronta para o sorteio.
Os times participantes devem estar registrados no sistema.
* Garantia de Sucesso:

Os times são sorteados de forma justa e aleatória para a partida.
* Cenário de Sucesso Principal:

O administrador acessa o painel de administração.
O administrador seleciona os times e seleciona a opção a opção "Sortear Times para Partida".
O sistema lista todas as partidas disponíveis para sorteio.
O administrador seleciona o campeonato para a qual deseja realizar o sorteio.
O sistema verifica a lista de times participantes registrados para a partida.
O sistema realiza o sorteio aleatório dos times de acordo com as regras definidas.
* Extensões:

Se ocorrerem problemas técnicos durante o sorteio, o sistema exibe uma mensagem de erro e permite que o administrador tente o sorteio novamente.
* Requisitos Especiais:

O sorteio deve ser realizado de maneira verdadeiramente aleatória e justa, sem viés ou manipulação.
Lista de Variantes Tecnológicas e de Dados:

O sistema deve ser capaz de gerar números aleatórios ou usar um algoritmo confiável para garantir o sorteio justo.
* Métodos de Entrada e Saída e Formatos de Dados Variáveis:

Entrada: Seleção da partida para sorteio.
Saída: Times sorteados.
Frequência de Ocorrência:

A frequência de ocorrência deste caso de uso depende do agendamento de partidas e da necessidade de realizar sorteios para determinar os times participantes. Geralmente, isso ocorre antes do início de cada partida.
* ##Editar Dados de Time
Escopo: Sistema de Gerenciamento de Times

Nível: Objetivo do Usuário

Ator Principal: Usuario

Interessados e Interesses:

Usuario: Deseja atualizar as informações do time, incluindo nome, imagem do escudo, abreviação e lista de competidores.
* Pré-condições:

O Usuario deve estar autenticado no sistema.
O time que deseja editar deve estar cadastrado no sistema.
* Garantia de Sucesso:

As informações do time são atualizadas com sucesso no sistema.
As informações do time refletidas no sistema estão precisas e em conformidade com as políticas do sistema.
* Cenário de Sucesso Principal:

O Usuario acessa seu painel de controle.
O Usuario seleciona a opção "Editar Dados do Time".
O sistema exibe um formulário com os dados atuais do time, incluindo nome, imagem do escudo, abreviação e lista de competidores.
O Usuario faz as edições desejadas nos campos relevantes.
O Usuario envia as alterações ao sistema.
O sistema verifica as informações atualizadas e as salva no banco de dados.
O sistema exibe uma mensagem de confirmação informando que as alterações foram bem-sucedidas.
Extensões:

Se ocorrerem erros durante a edição, como dados inválidos ou falta de permissão, o sistema exibe uma mensagem de erro e impede a atualização.
* Requisitos Especiais:

O sistema deve garantir que a imagem do escudo do time seja formatada corretamente e tenha um tamanho aceitável.
As atualizações devem ser refletidas em todas as instâncias relevantes do sistema, como páginas de perfil do time e listagens de competições.
* Lista de Variantes Tecnológicas e de Dados:

O sistema deve ser capaz de processar as atualizações de dados do time e armazená-las com segurança no banco de dados.
* Métodos de Entrada e Saída e Formatos de Dados Variáveis:

Entrada: Dados atualizados do time, como nome, imagem do escudo, abreviação e lista de competidores.
Saída: Mensagem de confirmação ou mensagem de erro.
* Frequência de Ocorrência:

A frequência de ocorrência deste caso de uso depende da necessidade de atualizar informações do time, como mudanças na lista de competidores ou na imagem do escudo. Geralmente, os times podem precisar editar suas informações periodicamente.


## * Remover Conta de Usuário
Escopo: Sistema de Gerenciamento de Contas

Nível: Objetivo do Usuário

Ator Principal: Usuário

* Interessados e Interesses:

Usuário: Deseja remover permanentemente sua conta no sistema.
Administradores: Precisam garantir que a solicitação de remoção seja autêntica e que todas as informações associadas à conta do usuário sejam devidamente excluídas.
* Pré-condições:

O usuário deve estar autenticado no sistema.
O usuário deve confirmar sua intenção de remover a conta.
* Garantia de Sucesso:

A conta do usuário é permanentemente removida do sistema.
Todas as informações associadas à conta do usuário, incluindo dados pessoais e histórico de atividades, são excluídas de forma segura.
* Cenário de Sucesso Principal:

O usuário acessa suas configurações de perfil.
O usuário encontra a opção "Remover Conta" e seleciona essa opção.
O sistema exibe uma mensagem de confirmação para garantir que o usuário realmente deseja excluir sua conta.
O usuário confirma sua intenção de remover a conta.
O sistema verifica a autenticidade da solicitação e a confirmação do usuário.
O sistema remove permanentemente a conta do usuário e todas as informações associadas.
* Extensões:

Se o sistema não conseguir verificar a autenticidade da solicitação ou encontrar problemas técnicos durante a remoção, ele exibe uma mensagem de erro e não remove a conta. O usuário é instruído a entrar em contato com o suporte.
* Requisitos Especiais:

A remoção de contas deve ser realizada de acordo com as regulamentações de privacidade de dados, garantindo a exclusão segura e definitiva de informações pessoais.
* Lista de Variantes Tecnológicas e de Dados:

Os dados da conta do usuário, incluindo informações pessoais, histórico de atividades e preferências, devem ser excluídos de todas as bases de dados e backups.
* Métodos de Entrada e Saída e Formatos de Dados Variáveis:

Entrada: Confirmação da intenção do usuário.
Saída: Mensagem de sucesso ou mensagem de erro.
Frequência de Ocorrência:

A frequência de ocorrência deste caso de uso depende das solicitações dos usuários para removerem suas contas.
Diversos:

Certifique-se de que o processo de remoção de conta seja reversível apenas mediante uma ação explícita do usuário, para evitar exclusões acidentais.
