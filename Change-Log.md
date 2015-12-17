## Change Log do Projeto

> Página destinada a documentação e anotações do andamento do Projeto.

## Semanas de 02/11/2015 a 18/12/2015

### Semana de 13/12/2015 a 18/12/2015

- 18/12 - Apresentação a Banca
- Commit de alterações do aplicativo
- 15/12 - Prévia

### Semana de 07/12/2015 a 13/12/2015

- Apresentada escrita finalizada;
- 10/12 - Entregue documentação;

### Semana de 30/11/2015 a 06/12/2015

- Reunião com Arakaki:
  - Arrumar conclusão;

- Finalizado e arrumado capítulo 4, conclusão, resumo;

### Semana de 23/11/2015 a 29/11/2015

- Reunião com Arakaki
  - Arrumar capítulo 3, 4 e conclusão;

- Iniciada alteração da parte escrita:
  - Passada apresentação da ferramenta para capítulo 3;
  - Em testes e resultados: criada tabela de comparações, cadastro de árvores como testes e apresentação de algumas funcionalidades;
  - Retirado texto que fala de introdução na conclusão;

### Semana de 16/11/2015 a 22/11/2015

- Resolvido erro da foto;
- Criada tela de detalhes do aplicativo (com visualização de foto)
- Arrumadas classes do aplicativo
- Finalizado capítulo 4 (testes e resultado) e conclusão - escrita;

### Semana de 09/11/2015 a 15/11/2015

- Continuada configuração para o deploy;
- Deploy realizado;
- Cadastro e testes com aplicativo e site;
- Erro ao enviar foto com aplicativo - com foto muito grande;

### Semana de 03/11/2015 a 08/11/2015

- Iniciada configuração para deploy;

---

## Semanas de 28/09/2015 a 02/11/2015

### Semana de 25/10/2015 a 02/11/2015

- Realizada tentativa de deploy com Heroku (porém não aceita criar bd com extensão postgis na versão gratuita);
- Verificado erro geocoding google (valor do bairro) - Ok;
- Cadastradas árvores;

- ### Reunião com Arakaki 29/10/2015
  - Alterar na documentação:
    - Introdução está faltando uma referencia (sobre PDAU - notícia);
    - Sobre as ferramentas, não é necessário falar sobre elas, somente criar texto com o motivo de as estar utilizando;
    - Adicionar requisitos da versão do aplicativo Android;
    - Adicionar diagrama de classes, estrutura do projeto para cadastrar, diagrama de sequencia;

### Semana de 19/10/2015 a 25/10/2015

- Alteração de ícones ao carregar árvores;
- Alterado valores de condição de raíz para apresentar informações mais completas ao visualizar árvore;

### Semana de 12/10/2015 a 18/10/2015

- Envio de imagem no cadastro com Django Rest Framework - String base64;

### Semana de 05/10/2015 a 11/10/2015

- Criado serializers: Tree e User;
- Carregar árvores para aplicativo;
- Alterado Django Rest Framework para realizar login - Retorna informações do usuário para criar sessão no app;
- Login de usuário já cadastrado no sistema web;

### Semana de 28/09/2015 a 04/10/2015

  - Estudando como passar informações do Android para o Django (App para Web): REST
    - Django Rest Framework
      - Authenticação;
      - Objetos json;

## Semanas de 31/08/2015 a 27/09/2015

### Semana de 22/09/2015 a 27/09/2015
  - Adicionado Session Management;
  - Testes:
    - Carregar dados json ao app;
    - Upload de foto e arquivo json (utilizando api do dropbox - teste);
    - Carregar dados json do dropbox para o app;
    - Adicionado projeto ao Github: [SalveUmaArvore-Android](https://github.com/barbaralluz/SalveUmaArvore-Android)

### Semana de 13/09/2015 a 21/09/2015
   - Adicionado ao projeto Salve Uma Árvore (Android Studio):
     - Tela Splash;
     - Tela de Login com Facebook, Google e usuários já cadastrados no sistema web;
     - Tela com Mapa (Localizando posição do usuário pelo gps);
     - Cadastro da Árvore com foto;
     - Sistema gera o bd sqlite, porém também gera json das árvores cadastradas;

### Semana de 06/09/2015 a 13/09/2015

   - Continuada criação de projetos teste:
     - Tela splash (inicial);
     - Login com Facebook;
     - Login com Google;
     - Teste com Google Maps;
     - Teste com OSMDroid;

   - Pesquisa:
     - Carregar dados json da web para app;

### Semana de 31/08/2015 a 06/09/2015
  - Pesquisadas outras alternativas de desenvolvimento de app:
    - Phonegap X Apache Cordova X Android Studio
      - Vantagens:
        - Desenvolvimento em HTML5;
        - Multiplataforma;
      - Desvantagens:
        - Pouca documentação;
        - E de como utilizar mapas no mesmo;

    - Iniciado desenvolvimento com Android Studio:
      - Devido prévio conhecimento;
      - Farta documentação e tutoriais;
      - Trabalho com mapas (até mesmo offline - utiliza somente o gps);

    - Criados projetos teste:
      - Cadastro de usuário e login;

      - Criado app que cadastra árvore, com dados locais, sqlite;
      - Pesquisado sobre como utilizar mapas (Google Maps e pesquisadas alternativas):
        - Encontrado OSMDroid - Utiliza o openstreetmap e funciona offline, é possível gerar o mapa de uma região através do Mobile Atlas Creator e disponibilizar dentro do app;

      - Pesquisado como gerar Json dos dados;

      - Documentação:
        - 3º capítulo
          - Requisitos;

## Semana de 24/08/2015 a 30/08/2015

- Alteradas views de estatísticas, detalhes, form e busca de árvores para versão mobile - utilizado collapse;
- Adicionadas escalas nas páginas de detalhes;
- Arrumado modal de busca do google (fechar modal ao clicar em endereço);
- Views para mobile = tablet;
- Feito cronograma;
- Criado app teste kivy;

- Escrita
  - Criados rascunhos (+ info das ferramentas, dados crowdsourcing, endereços do brasil) para add a documentação;

---

## Semana de 16/08/2015 a 23/08/2015

- Adicionado filtro ao mapa - possibilidade de pesquisar árvores por condição, necessidade de manutenção, presença de rede elétrica, condição das raízes;
- Alterada página de login e registro - mais simples (para as duas versões);
- Arrumada página de busca de árvores;
- Adicionadas estatísticas  por condição, necessidade de manutenção, presença de rede elétrica, condição das raízes;
- Adicionados novos dados a páginas de detalhes;
- [[Issue #20| https://github.com/barbaralluz/TG/issues/20]] - Consertado erro da página de cadastro (municipio e estado);
- Fechada [[Issue #19| https://github.com/barbaralluz/TG/issues/19]] - Consertado erro das estatísticas;
- Fechada [[Issue #13| https://github.com/barbaralluz/TG/issues/13]] - relacionada a construção das estatísticas;
- Fechada [[Issue #9| https://github.com/barbaralluz/TG/issues/9]] - lista de árvores já foi arrumada (busca e minhas árvores);

* Para a versão mobile:
  - Falta somente arrumar página de cadastro e detalhes;
  - Funções Ok na versão mobile : Mapa, Cadastro da Árvore, Estatísticas, Minhas Árvores;

* Versão App
  - Dados no Android Studio (Geoson) - iniciado testes;

---

## Semana de 10/08/2015 a 16/08/2015

- Alterado cadastro de árvore para os campos pesquisados de acordo com a literatura e adicionado a documentação;
- Pesquisa sobre django-select2: para cadastro de espécies e busca no cadastro de árvore (ainda nao implementado);
- Adicionado ao capítulo 2: Gestão da Arborização Urbana;
- Alterado mapa, detalhes e ícones das árvores;
- Possibilidade de criar app (Android Studio);

---

## Semana de 03/08/2015 a 09/08/2015

- Estatísticas com os totais e porcentagem - Pie Chart;
- Arrumado apresentação de dados de endereço (detalhes e lista);
- Pesquisado campos para cadastro da árvore - quais campos manter e add (add depois ao doc.).
- Começado a arrumar tree_form para versão mob;
- Pesquisada maneira de delimitar onde usuário pode clicar no mapa(somente no país);
- e como deletar comentário com ajax;

---

## Semana de 20/07/2015 a 02/08/2015

- Alterado comentários com django-fluent-comments (ajax);
- Adicionada informações e mapa a página de detalhes;
- Adicionado mapa a página de deletar árvore;
- Adicionado dados de quantidade de árvores por estado e cidade (versão mobile);

### DOCUMENTAÇÃO

- Arrumado arquivo .doc e adicionado tópicos ao segundo capítulo;

---

## Semana de 13/07/2015 a 19/07/2015

- Adicionado botão de login com facebook(teste com dois usuários - ok)
- Arrumado geolocation do cadastro de árvores, alguns lugares não apareciam dados de estado e cidade;
- Criada página de detalhes da árvore (pode ser acessada pela lista de árvores ou pelo mapa);

* Observação: Foi verificado erros no cadastro de árvore, ao realizar teste em lugares diferentes:
  - Alguns locais não aparecia estado e cidade;
  - Depois de cadastrada a árvore, ao abrir página para editar dados, localização no mapa estava errada;
  - CÓDIGO ALTERADO, NOVOS TESTES REALIZADOS - OK

- Adicionado app threadedcomments para que possam ser adicionados comentários as árvores. - Arrumar somente para que somente usuários logados possam add comentários.

### DOCUMENTAÇÃO

Arrumar arquivo .doc e enviar para o Arakaki. 

---

## Semana de 06/07/2015 a 12/07/2015

- Municipio e Estado estão sendo puxados do banco de dados - utilizado django-municipios;
- Busca de endereços somente no Brasil.
- Começado a utilizar o Django User Agents com a página inicial e lista - _**de preferencia criar templates responsivos**_;
- Adicionados botões para editar e excluir árvore - Em "Minhas Árvores";

OBS: Para a versão mobile está sendo utilizado o django user agents, pois traz informações do dispositivo do usuário, diferente do django mobile (alterações somente dos templates)

---

## Semana de 29/06/2015 a 03/07/2015

#### 20150629 - Algumas alterações:
  1. Iniciada alteração da lista de árvores com os filtros.
  1. Alterado títulos (LISTA, ADD e MEU PERFIL) no menu;
  1. Alterado título do template base, retirado footer e img de background das páginas. - _**Layout será alterado novamente no final do projeto, por enquanto está sendo focado funcionalidades da aplicação**_

- Adicionado nos mapas:
  - No mapa dar um "share location" e mostrar as árvores e disponibilizar botão para dar um "share location" no momento que o usuário quiser;

- Analisado código e requirements do Mapa Cidadão (TG do Marcelo):
  - No mapa cidadão está sendo utilizado o [Django User Agents](https://www.djangopackages.com/packages/p/django-user_agents/) (Um pacote Django que permite a fácil identificação de navegador, sistema operacional e dispositivo de informação do visitante, incluindo se o visitante usa um telefone celular, tablet ou um dispositivo capaz de toque).
  - Dar uma lida melhor nos outros existentes(https://www.djangopackages.com/grids/g/mobile/).

* _**Estudando AJAX e Django**_

* Análise da versão mobile do "OpenTreeMap"
  1. Existe a versão iOS e [Android](https://github.com/OpenTreeMap/otm-android) (desenvolvido com Android Studio - Java);

  2. Os dados são "puxados" também por json.

- Para add [comentários](https://www.djangopackages.com/grids/g/commenting/)

---

## Semana de 27/06/2015 a 31/06/2015

- Criado logo para o projeto: Salve uma Árvore - aumentar interesse dos usuários pela aplicação;

- Realizado teste de layout com dois usuários e verificado que é necessário realizar atualizações posteriores (principalmente diminuir o numero de passos necessários para cadastrar uma árvore, de preferência já logar e aparecer opção para cadastrar; - _**SERÁ REALIZADO POSTERIORMENTE, PRIMEIRAMENTE ESTÁ SENDO MELHORADAS AS FUNCIONALIDADES DO SISTEMA E CRIAÇÃO DA VERSÃO MOBILE;**_