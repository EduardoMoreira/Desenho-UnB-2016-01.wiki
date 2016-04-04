### **Versão 0.2**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/04/2016|0.1|Criação do documento|Matheus Silva
04/04/2016|0.2|Organização do documento|Omar Junior

# 1. Definição
Documento que utiliza de uma forma pré e pós-condição para descrever modificações detalhadas em objetos em um modelo de domínio, como resultado de uma operação do sistema (LARMAN, 2007).

# 2. Contratos de operações

## CO01
**Nome da Operação:** InserirAnimal()

**Referência Cruzada:** [UC01 - Cadastrar animais](UC01 - Cadastrar animais)

**Pré-condições:** O funcionário ou fazendeiro está devidamente autenticado no sistema.

**Pós-condições:** 
* Uma instância *animal* de Animal foi criada com seus dados básicos.

