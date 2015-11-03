# Página Inicial

## Histórico de Mudanças do Projeto

### 20151103 - Alterado width e heigh das imagens nas listas dos usuário e busca [[Commit|https://github.com/barbaralluz/TG/commit/3d524e1]]

- Imagens estavam muito grande, alterado width e heigh das imagens nas listas de usuário e busca - versão mobile;
- Fechada [[Issue #23| https://github.com/barbaralluz/TG/issues/23]]

---

### 20151102 - Utilizado Django Rest Framework para comunicação com app Android, arrumado erro geocoding no Cadastro de Árvore, alterado texto de Condição de Raízes no model [[Commit|https://github.com/barbaralluz/TG/commit/90da335]]

- Adicionado código a View, criado Serializers;
- Consertado erro com geocoding google;
- Mudança no texto de Condição de Raízes no Model;
- Fechada [[Issue #22| https://github.com/barbaralluz/TG/issues/22]]

---

### 20150830 - Alteradas views estatísticas, detalhes, form e busca para versões tablet e mobile; add escalas dos mapas na pag de detalhes, arrumado modal busca de endereço do google [[Commit|https://github.com/barbaralluz/TG/commit/0809ae6]]

- Alteradas views de estatísticas, detalhes, form e busca de árvores para versão mobile - utilizado collapse;
- Adicionadas escalas nas páginas de detalhes;
- Arrumado modal de busca do google (fechar modal ao clicar em endereço);
- Views para mobile = tablet;
- Fechada [[Issue #21| https://github.com/barbaralluz/TG/issues/21]]

---

###20150823 - Adicionado filtro ao mapa, alteradas páginas de login e registro, página de busca, estatísticas, issues #9, #13, #19, #20 fechadas [[Commit|https://github.com/barbaralluz/TG/commit/c0b4ece]]

- Adicionado filtro ao mapa - possibilidade de pesquisar árvores por condição, necessidade de manutenção, presença de rede elétrica, condição das raízes;
- Alterada página de login e registro - mais simples (para as duas versões);
- Arrumada página de busca de árvores;
- Adicionadas estatísticas  por condição, necessidade de manutenção, presença de rede elétrica, condição das raízes;
- Adicionados novos dados a páginas de detalhes;
- [[Issue #20| https://github.com/barbaralluz/TG/issues/20]] - Consertado erro da página de cadastro (municipio e estado);
- Fechada [[Issue #19| https://github.com/barbaralluz/TG/issues/19]] - Consertado erro das estatísticas;
- Fechada [[Issue #13| https://github.com/barbaralluz/TG/issues/13]] - relacionada a construção das estatísticas;
- Fechada [[Issue #9| https://github.com/barbaralluz/TG/issues/9]] - lista de árvores já foi arrumada (busca e minhas árvores);

---

###20150816 - Alterado tree_form [[Commit|https://github.com/barbaralluz/TG/commit/1efb35b]] 
- Alterado cadastro de árvore para os campos pesquisados de acordo com a literatura e adicionado a documentação;
- Alterado mapa, detalhes e ícones das árvores por condição de árvores;
* [[Issue #12| https://github.com/barbaralluz/TG/issues/12]] fechada.
* [[Issue #19| https://github.com/barbaralluz/TG/issues/19]] aberta - erro com estatísticas.

---

###20150809 - Alterado gráfico com estatísticas, dados de endereço, arrumando tree_form_mob [[Commit|https://github.com/barbaralluz/TG/commit/a2637b8]] 
- Estatísticas com os totais e porcentagem- Pie Chart;
- Arrumado apresentação de dados de endereço (detalhes e lista);
- Começado a arrumar tree_form para versão mob;
* [[Issue #18| https://github.com/barbaralluz/TG/issues/18]] criada e fechada.

---

###20150802 - Alterado mecanismo para comentários, adicionada informações e mapas a página de detalhes e exclusão, dados por cidade e estado (mobile) [[Commit|https://github.com/barbaralluz/TG/commit/40c9dee]] 
- Alterado comentários com django-fluent-comments (ajax);
- Adicionada informações e mapa a página de detalhes;
- Adicionado mapa a página de deletar árvore;
- Adicionado dados de quantidade de árvores por estado e cidade (versão mobile);
* [[Issue #7| https://github.com/barbaralluz/TG/issues/7]] fechada.

---

###20150719 - Arrumado cadastro de árvores, criada página de detalhes com comentários [[Commit|https://github.com/barbaralluz/TG/commit/157d2ac]] 
- Adicionado botão de login com facebook(teste com dois usuários - ok)
- Arrumado geolocation do cadastro de árvores, alguns lugares não apareciam dados de estado e cidade;
- Criada página de detalhes da árvore (pode ser acessada pela lista de árvores ou pelo mapa);
- Adicionado app threadedcomments para que possam ser adicionados comentários as árvores.
* [[Issue #17| https://github.com/barbaralluz/TG/issues/17]] fechada.

---

###20150711 - Municipios e estados sendo puxados do bd, utilização do django user agents para versão mobile [[Commit|https://github.com/barbaralluz/TG/commit/56ad00c]] 
- Municipio e Estado estão sendo puxados do banco de dados - utilizado django-municipios;
- Busca de endereços somente no Brasil.
- Começado a utilizar o Django User Agents com a página inicial e lista - de preferencia criar templates responsivos;
- Adicionados botões para editar e excluir árvore - Em "Minhas Árvores";
* [[Issue #11| https://github.com/barbaralluz/TG/issues/11]] fechada.
* [[Issue #5| https://github.com/barbaralluz/TG/issues/5]] - visualização de todas as árvores em mapa fechada.

---

###20150705 - Adicionado filtro em listagem de mapas, adicionado botão de localização em mapas [[Commit|https://github.com/barbaralluz/TG/commit/944750a]] 
* 20150629 - Iniciada alteração da lista de árvores com os filtros.
- Alterado títulos (LISTA, ADD e MEU PERFIL) no menu;
- Alterado   título do template base, retirado footer e img de background das páginas.  
- Adicionado minhas árvores;
- Mecanismo de pesquisa em listagem;
* [[Issue #10| https://github.com/barbaralluz/TG/issues/10]] fechada.

---

### 20150629 - Melhoria busca de endereço, layout, gráficos [[Commit|https://github.com/barbaralluz/TG/commit/ac454f0]] 
* Alterado "Me localize" - Para localizar usuário ao acessar a página de cadastro;
* Começada alteração de layout para uma de mais fácil acesso:
  - Retirado menu lateral - uma menor será colocada posteriormente se necessário;
  - Adicionado items no menu (acima) principal.

* Alterado mecanismo de busca de endereço:
  - Google:
    - Usuário informa endereço, e se não encontrado aparecerá "Você quis dizer: " com opções;
    - Se mesmo assim não encontrar endereço, mostrará mensagem na tela orientando a como informar o endereço para realizar nova busca novamente;
    - Usuário precisa selecionar na lista de encontrados, o endereço.

  - Nominatim:
    - Mostra "carregando ..." enquanto realiza busca;

* Criados gráficos de barras que totalizam árvores por cidade e estado (realizada pesquisa e não foi encontrado dados censitários de bairro) - Com chart.js;
* Criado logo "Salve uma Árvore";
* Instalado app municipios e dados de estados e municipios no bd (falta implementar no formulário de cadastro de árvore);
* Ponto de Referencia alterado para charfield ao invés de textfield (não há necessidade de um campo maior);
* [[Issue #16| https://github.com/barbaralluz/TG/issues/16]] criada e fechada. 

---

### 20150612 - Melhoria dos templates [[Commit|https://github.com/barbaralluz/TG/commit/3774fc7]] 
* Template da página control_panel colocada como base para as outras páginas quando usuário está logado.  
* Removido html repetido (e confuso) das páginas.  
* [[Issue #8| https://github.com/barbaralluz/TG/issues/8]] criada e fechada.  

---  

### 20150610 - Melhoria do código do formulário de cadastro de Árvores [[Commit|https://github.com/barbaralluz/TG/commit/1c68636]] 
* Alteradas funções, deletadas linhas repetidas e adicionados comentários para melhor entendimento do código da página.  
* Deletado formulário "tree_form_nominatim.html" que estava sendo utilizado para testes (não é mais necessário, pois mecanismo de busca do nominatim está integrado a página de cadastro de Árvores.  
* [[Issue #4| https://github.com/barbaralluz/TG/issues/4]] criada e fechada.  

---  

### 20150608 - Add "Tab" para escolha de mecanismo de busca de endereço (Google e Nominatim) [[Commit|https://github.com/barbaralluz/TG/commit/d071c75e6f75276689b02e62e97163b5b10e565a]] 
* Add elemento "Tab" com bootstrap (tabbable-panel) onde usuário pode escolher qual mecanismo de busca que preferir - Google ou Nominatim.  
*Referem-se a reunião na ZNC (20150601).  
*[[Issue #3| https://github.com/barbaralluz/TG/issues/3]] criada e fechada.  
 
---  
  
### 20150514 - Alteração de layout (Exemplo)  [[Commit|https://github.com/barbaralluz/TG/commit/edec3a578ed]] 
* Realizada alterações de CSS para <...>.  
* Essas alterações foram necessárias por causa disso, disso e disso.  
* Referem-se a reunião realizada na ZNC ... etc.  

