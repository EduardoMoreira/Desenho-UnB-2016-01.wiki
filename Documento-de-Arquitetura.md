### **Versão 1.2**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
01/04/2016|1.0|Criação do documento|Omar Junior
03/04/2016|1.1|Elaboração da seção 4.1|Omar Junior
03/04/2016|1.2|Inclusão do Diagrama de Classes|Eduardo Moreira


# 1. Introdução 

## 1.1. Finalidade
	
Este documento fornece uma visão geral da arquitetura do FarManager através de vários diagramas seguindo os padrões da UML, fornecendo visões arquiteturais diferentes para ilustrar os diversos aspectos da aplicação. 

## 1.2. Escopo
	
A arquitetura do projeto FarManager é fundamentada e detalhada,  para servir como base a equipe de desenvolvimento da aplicação, apresentando como será o comportamento do sistema.

## 1.3. Refência

Este documento possui referência a outros artefatos que descrevem o sistema do FarManager, são eles:

* [Especificação suplementar](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Especifica%C3%A7%C3%A3o%20Suplementar);
* Descrição dos casos de uso.  

# 2. Visão Geral 

Este documento descreve os limites da arquitetura do sistema FarManager, que será uma aplicação voltada para auxiliar as necessidades da fazenda do cliente.

#### Este documento está organizado em seções, que estão dispostas da seguinte maneira (ocultando-se a presente seção):

**Representação da arquitetura** - Esta seção apresenta o modelo de arquitetura padrão que será seguido para o desenvolvimento do sistema.

**Metas e Restrições de Arquitetura** - Esta seção apresenta os requisitos não funcionais do software que irão impactar os objetivos da arquitetura do projeto.

**Visão dos casos de uso** - Esta seção apresenta o diagrama de caso de uso do projeto de forma simplificada, para entender mais sobre cada caso de uso se tem a necessidade de selecionar o caso de uso que o leitor será redirecionado.

**Visão lógica** - Esta seção apresenta como será trabalhado a arquitetura da aplicação bem como a divisão dos pacotes.

## 2.1. Representação da Arquitetura

O sistema será desenvolvido de acordo com as camadas básicas para o desenvolvimento de aplicações desktop em java, seguindo o **Padrão MVC** - **Model**, **View** e **Controller**, onde pode ser modelada e implementada da seguinte forma.

* **View** - Representa a camada mais próxima do cliente que roda através da própria aplicação desktop. É através dela que o usuário poderá interagir e fazer as requisições no sistema.

* **Model** - Representa a camada de negócios da aplicação, nesta camada ficam as classes de negócios. 

* **Controller** - Representa a camada onde será executado todos os cálculos e operações lógicas.

---
---
---

A imagem a seguir apresenta como cada camada se comunica.

![Arquitetura MVC](http://i.imgur.com/bobxReu.png)

# 3. Metas e Restrições da Arquitetura

Os requisitos não funcionais estão documentados na [Especificação Suplementar](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Especifica%C3%A7%C3%A3o%20Suplementar) eles definem os limites do sistema que afetam de forma direta a arquitetura do sistema.

## 3.1. Visão dos Casos de Uso

![Use Case Diagram](http://i.imgur.com/mrZAfXf.png)

O sistema é composto pelos casos de uso apresentados na imagem a cima, cada qual refletindo em uma funcionalidade ao sistema abaixo estão os links para entender de forma detalhada o comportamento de cada caso de uso. 

<LINK COMPARTILHAR PRODUTO>
<LINK VISUALIZAR CATALOGO DE PRODUTOS>
<LINK SIMULAR CUSTO>
<LINK REGISTRAR COMENTÁRIO>
<LINK SOLICITAR VISITA DE MANUTENÇÃO>
<LINK DISPONIBILIZAR COMENTÁRIO DO CLIENTE> 
<LINK SOLICITAR VISITA TÉCNICA>
<LINK MANTER CATÁLOGO DE PRODUTOS>

# 4. Visão lógica

Nesta seção estão representados os subsistemas e pacotes que constituem o modelo de design do FarManager, e também, sua decomposição em termos de camadas e hierarquia de pacotes.

## 4.1. Visão Geral

![](http://imgur.com/1xJO8BN.png)

A Figura acima ilustra o modelo de design arquitetural da aplicação FarManager. A estruturação dos pacotes se dá a partir do padrão MVC (Model-View-Controller), já apresentado nas seções anteriores, sendo View, Controller e Model pacotes de nível superior, dispostos hierarquicamente, que servem como “pilares” arquiteturais.
O funcionamento da aplicação se dará da seguinte forma: O cliente irá interagir com a camada View, que por sua vez enviará uma requisição para uma Controller específica que manipulará dados (advindos da Base de dados) de um objeto da camada Model, processando-os e retornando para a View o resultado da operação requisitada pelo cliente.

## 4.2. Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![](http://imgur.com/wK93PoB.png)

Nesta seção são descritos os sub-pacotes e classes que compõem os pacotes de nível superior ilustrados na Figura{id_figura} acima.

### 4.2.1. View
A View é composta por três sub-pacotes: JSP, CSS e JavaScript.

O sub-pacote JSP(JavaServer Pages) é responsável por manter as páginas web baseadas em HTML e XML, separando estes documentos do código Java.

No sub-pacote CSS(Cascading Style Sheets) estão dispostos os arquivos responsáveis por definir a apresentação da páginas web presentes no JSP, funcionando como uma folha de estilo.


Já no JavaScript estão dispotos os scripts que são executados do lado do cliente(client-side) pelos navegadores web e que alterão o conteúdo do documento exibido dinamicamente. 

### 4.2.2. Controller
A Controller é composta por: Servelet.

No sub-pacote Servelet estão os arquivos responsáveis por estender as funcionalidades de um servidor. Os arquivos Servelet recebem as requisições do cliente e os redirecionam para uma classe Controller, que por sua vez processa as informações e as repassa novamente ao cliente por meio da View.

### 4.2.3. Model
A Controller é composta por: DAO e classes de Modelo

O sub-pacote DAO( Data Access Object) contém os arquivos que irão realizar todas as funcionalidades de banco de dados, tais como obter as conexões, mapear objetos Java para tipos de dados SQL ou executar comandos SQL. Os arquivos da DAO se comunicam com as classe Model persistindo seu estado na Base de dados.

[Diagrama de Classes](Diagrama de Classes)