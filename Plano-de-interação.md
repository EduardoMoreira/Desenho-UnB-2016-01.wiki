### **Versão 1.1**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
03/04/2016|1.0|Criação do documento|Omar Junior
03/04/2016|1.1|Revisão do documento|Eduardo Moreira

# 1. Introdução
[A introdução do Plano de Iteração deve fornecer uma visão geral de todo o documento. Ela deve incluir a finalidade, o escopo, as definições, os acrônimos, as abreviações, as referências e a visão geral deste Plano de Iteração.]

## 1.1. Finalidade
Este documento tem a finalidade de auxiliar no planejamento de tarefas e atividades a serem realizadas na iteração 0 deste projeto.
## 1.2. Escopo
Este Plano de Iteração é referente ao projeto da aplicação FarManager, aplicação que visa o auxílio do planejamento e controle de recursos de uma fazenda agropecuária. Ele auxiliará na organização da equipe de _stakeholders_ que realizam as atividades de gerenciamento e desenvolvimento do projeto.

## 1.3. Definições, Acrônimos e Abreviações
Para uma melhor comunicação com este Plano acesse o [Glossário](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Gloss%C3%A1rio) que contém os termos técnicos e não-técnicos comumente utilizados.

## 1.4. Referências
Documento|Descrição|Data de Criação|Autor
---------|---------|---------------|-----
Glossário|Lista de termos relevantes e suas definições. Visa minimizar esse problema de comunicação e ambiguidade nos requisitos |Criação do documento|Omar Junior

## 1.5. Visão Geral
#### Este documento está organizado em seções, que estão dispostas da seguinte maneira (Ocultando-se a presente seção):

**Plano** – Esta seção fornece informações acerca do que será realizado nessa iteração do projeto. O mesmo é apresentado através de uma uma tabela composta por:
* **Marco** - pontos significativos do projeto, podendo ser eventos ou documentos que apresentam relevância ao projeto;
* **Descrição** - breve explicação sobre o marco;
* **Recursos** - recurso humanos envolvidos na realização de tal marco; e,
* **Documento relacionado** - documento que se relaciona com o marco em questão.

**Casos de Uso** – Esta seção visa apresentar os casos de uso que serão desenvolvidos nesta iteração.

**Critérios de Avaliação** – Esta seção apresenta quais os critérios utilizados para determinar a conclusão parcial ou total da iteração.

# 2. Plano
## Iteração 1
Marco|Descrição|Recursos|Documento relacionado
-----|---------|--------|---------------------
Busca e consolidação do Tema|Realizar escolha do tema através de reuniões informais com a equipe do projeto|Ebenézer Andrade, Eduardo Moreira, Matheus Silva e Omar Junior|[5W2H](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/5W2H)
[Cronograma geral](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Cronograma)|Documento para auxiliar no planejamento e organização do projeto|Ebenezer Andrade|---
[Organograma](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Organograma)|Abstração do tema|Ebenezer Andrade|---
[Modelo de caso de uso](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Modelo%20de%20Caso%20de%20Uso)|Modelo da funcionalidade e ambiente do sistema|Ebenezer Andrade e Omar Junior|[Organograma](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Organograma)
[Documento de Visão](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Documento%20de%20Vis%C3%A3o)|Fornece uma visão geral da aplicação|Eduardo Moreira e Matheus Silva|[Modelo de caso de uso](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Modelo%20de%20Caso%20de%20Uso)
[Regras de negócio](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Regras-de-Neg%C3%B3cio)|Ditam como um domínio ou negócio pode operar|Ebenezer Andrade|---
[Modelo de domínio](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Modelo%20de%20Dom%C3%ADnio)|Modelo de visualização dos conceitos de domínio|Ebenezer Andrade e Omar Junior|---
[Especificação suplementar](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Especifica%C3%A7%C3%A3o%20Suplementar)|Requisitos que influenciam mas não criam funcionalidades por si próprios do sistema|Matheus Silva, Omar Junior e Eduardo Moreira|---
[Documento de Arquitetura](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Documento%20de%20Arquitetura)|Fornece uma visão geral da arquitetura do sistema|Eduardo Moreira e Omar Junior|[Documento de Visão](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Documento%20de%20Vis%C3%A3o)[Especificação suplementar](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Especifica%C3%A7%C3%A3o%20Suplementar)
[Glossário](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Gloss%C3%A1rio)|Lista de termos relevantes e suas definições|Eduardo Moreira e Omar Junior|---
[Folha de Estilo](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Folha%20de%20Estilo)|Padrão de codificação do projeto|Matheus Silva e Eduardo Moreira|---
[Contrato de Operações](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Contrato-de-Opera%C3%A7%C3%B5es)|Documento que utiliza de uma forma pré e pós-condição para descrever modificações detalhadas em objetos em um modelo de domínio, como resultado de uma operação do sistema|Matheus Silva|---

# 3. Casos de Uso
Para esta iteração foram priorizados dois casos de uso:
* UC01 - Cadastrar animais
* UC02 - Cadastrar terras

Essa priorização pode ser vista na versão 1.1 do [Modelo de casos de uso](https://github.com/EduardoMoreira/Desenho-UnB-2016-01/wiki/Modelo%20de%20Caso%20de%20Uso) onde vê-se esses dois casos de uso destacados com cor diferente dos demais.

# 4. Critérios de Avaliação
Os seguintes critérios devem ser totalmente atingidos para que a iteração tenha atingido plenamente seus objetivos:
* Produto já em funcionamento com já algumas características básicas de inserção e exclusão de um animal;
* Apresentação de telas navegáveis e de fácil entendimento para o cliente.