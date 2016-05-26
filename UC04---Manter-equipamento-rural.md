### **Versão 0.1**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
26/05/2016|0.1|Criação do documento|Omar Junior

## UC05 - MANTER EQUIPAMENTO RURAL

#### Descrição:
Esse caso de uso é destinado ao fazendeiro que ao utilizar a aplicação poderá desfrutar de cadastrar, alterar, visualizar e excluir equipamentos rurais.

#### Ator principal
Fazendeiro

### Fluxo de Eventos

#### Fluxo Principal
Este caso de uso é iniciado quando o fazendeiro escolhe a opção de cadastrar equipamento rural.

Nesta página haverão as seguintes opções:
* Cadastrar equipamento rural
* Visualizar listagem de equipamentos rurais [FA01]
* Alterar equipamento rural [FA02]
* Excluir equipamento rural [FA03]

  1. O fazendeiro seleciona a opção: Cadastrar novo equipamento rural.
  2. O sistema solicita o preenchimento dos dados do equipamento rural. [RN01]
  3. O fazendeiro preenche os dados do equipamento rural.
  4. O sistema faz validação dos preenchidos. [FE01]
  5. O fazendeiro solicita a confirmação do cadastro do equipamento rural.
  6. O sistema apresenta uma mensagem de confirmação do cadastro.
  7. O caso de uso é encerrado.

#### Fluxos alternativos:

* **[FA01] Visualizar listagem de equipamentos rurais**

  1. O fazendeiro seleciona a opção: Visualizar listagem de equipamentos rurais.
  2. O sistema exibe uma lista com todos os equipamentos rurais cadastrados até o momento.
  3. O fazendeiro, ao clicar em um animal, poderá alterar ou excluir esse equipamento rural. [FA02][FA03]
  4. O caso de uso é encerrado.
    
* **[FA02] Alterar equipamento rural**
  
  1. O fazendeiro seleciona a opção: Alterar um equipamento rural.
  2. O sistema exibe uma lista com todos os equipamentos rurais disponíveis.
  3. O fazendeiro seleciona o equipamento rural que deseja alterar.
  4. O sistema exibe o formulário do equipamento rural preenchido.
  5. O fazendeiro realiza as alterações desejadas e solicita a confirmação da(s) alteração(oẽs).
  6. O sistema apresenta uma mensagem de confirmação da alteração.
  7. O caso de uso é encerrado.

* **[FA03] Excluir equipamento rural**

  1. O fazendeiro seleciona a opção: Excluir um equipamento rural.
  2. O sistema exibe uma lista com todos os equipamentos rurais disponíveis.
  3. O fazendeiro seleciona o equipamento rural que deseja excluir.
  4. O sistema solicita confirmação para a exclusão.
  5. O fazendeiro confirma a solicitação da exclusão.
  6. O sistema exibe uma mensagem confirmando a exclusão do equipamento rural.
  7. O caso de uso é encerrado.