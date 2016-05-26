### **Versão 0.1**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
26/05/2016|0.1|Criação do documento|Omar Junior

## UC05 - MANTER FUNCIONÁRIO

#### Descrição:
Esse caso de uso é destinado ao fazendeiro que ao utilizar a aplicação poderá desfrutar de cadastrar, alterar, visualizar e excluir funcionários.

#### Ator principal
Fazendeiro

### Fluxo de Eventos

#### Fluxo Principal
Este caso de uso é iniciado quando o fazendeiro escolhe a opção de cadastrar funcionário.

Nesta página haverão as seguintes opções:
* Cadastrar funcionário
* Visualizar listagem de funcionários [FA01]
* Alterar funcionário [FA02]
* Excluir funcionário [FA03]

  1. O fazendeiro seleciona a opção: Cadastrar novo funcionário.
  2. O sistema solicita o preenchimento dos dados do funcionário. [RN01]
  3. O fazendeiro preenche os dados do funcionário.
  4. O sistema faz validação dos preenchidos. [FE01]
  5. O fazendeiro solicita a confirmação do cadastro do funcionário.
  6. O sistema apresenta uma mensagem de confirmação do cadastro.
  7. O caso de uso é encerrado.

#### Fluxos alternativos:

* **[FA01] Visualizar listagem de funcionários**

  1. O fazendeiro seleciona a opção: Visualizar listagem de funcionários.
  2. O sistema exibe uma lista com todos os funcionários cadastrados até o momento.
  3. O fazendeiro, ao clicar em um animal, poderá alterar ou excluir esse funcionário. [FA02][FA03]
  4. O caso de uso é encerrado.
    
* **[FA02] Alterar funcionário**
  
  1. O fazendeiro seleciona a opção: Alterar um funcionário.
  2. O sistema exibe uma lista com todos os funcionários disponíveis.
  3. O fazendeiro seleciona o funcionário que deseja alterar.
  4. O sistema exibe o formulário do funcionário preenchido.
  5. O fazendeiro realiza as alterações desejadas e solicita a confirmação da(s) alteração(oẽs).
  6. O sistema apresenta uma mensagem de confirmação da alteração.
  7. O caso de uso é encerrado.

* **[FA03] Excluir funcionário**

  1. O fazendeiro seleciona a opção: Excluir um funcionário.
  2. O sistema exibe uma lista com todos os funcionários disponíveis.
  3. O fazendeiro seleciona o funcionário que deseja excluir.
  4. O sistema solicita confirmação para a exclusão.
  5. O fazendeiro confirma a solicitação da exclusão.
  6. O sistema exibe uma mensagem confirmando a exclusão do funcionário.
  7. O caso de uso é encerrado.