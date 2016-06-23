### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
22/05/2016|1.0|Criação do documento e preenchimento dos tópicos|Matheus Silva

### Resumo da solução

Utilização do padrão Observer para garantir a atualização do estoque a partir de entradas e saídas de grãos (milho e soja).

### Fatores

* Atualização automática do estoque de grãos.

### Solução

Utilizou-se de um padrão de projeto GoF da categoria comportamental chamado _Observer_. Criou-se então uma classe - **MovimentacaoGrao** (_ConcreteSubject_) - que é observada pelas classes - **Milho e Soja** (_ConcreteObserver_) - quando ocorre uma movimentação de grãos no estoque, isto é, uma entrada ou saída de milho ou soja, estes são atualizados em sua quantidade automaticamente.

Caso haja a necessidade de acrescentar um novo tipo de grão, este é facilmente adicionado à estrutura devido a interface - **Grao** (_Observer_) - que garante a implementação dos métodos por parte das classes concretas possibilitando sua atualização automática.

Para ver a solução com uma maior detalhamento (Modelagem e implementação) visitar a página do padrão: [Observer](Observer).

### Motivação

Tem-se a necessidade de conhecer a quantidade de cada um dos grãos em estoque, no caso, milho e soja. Dessa forma, ao registrar a entrada ou saída de grãos seria interessante que a quantidade desses grãos em estoque fossem atualizadas automaticamente, mantendo o fazendeiro sempre informado da quantidade de grãos retida em seu estoque, o que o auxilia na gestão da Fazenda. 


### Problemas não resolvidos

Não houve problemas não resolvidos.

### Alternativas consideradas

Não foram consideradas outras alternativas.