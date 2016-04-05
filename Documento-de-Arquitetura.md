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

[Modelo de caso de uso](Modelo de caso de uso)


# 4. Visão lógica


## 4.1. Visão Geral


## 4.2. Pacotes de Design Significativos do Ponto de Vista da Arquitetura


### 4.2.1. View


### 4.2.2. Controller


### 4.2.3. Model
