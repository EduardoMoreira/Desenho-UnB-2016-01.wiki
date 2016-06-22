### **Versão 0.1**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
21/06/2016|0.1|Criação do documento|Omar Junior

## UC01 - MANTER ORDENHA

#### Descrição:
Esse caso de uso é destinado ao funcionário que ao utilizar a aplicação poderá desfrutar de cadastrar, alterar, visualizar e excluir ordenhas.

#### Ator principal
Funcionário

### Fluxo de Eventos

#### Fluxo Principal
Este caso de uso é iniciado quando o funcionário escolhe a opção de cadastrar ordenha.

Nesta página haverão as seguintes opções:
* Cadastrar ordenha
* Visualizar listagem de ordenhas [FA01]
* Alterar ordenha [FA02]
* Excluir ordenha [FA03]

  1. O funcionário seleciona a opção: Cadastrar nova ordenha.
  2. O sistema solicita o preenchimento dos dados da ordenha. [RN01]
  3. O funcionário preenche os dados da ordenha.
  4. O sistema faz validação dos preenchidos. [FE01]
  5. O funcionário solicita a confirmação do cadastro da ordenha.
  6. O sistema apresenta uma mensagem de confirmação do cadastro.
  7. O caso de uso é encerrado.

#### Fluxos alternativos:

* **[FA01] Visualizar listagem de ordenhas**

  1. O funcionário seleciona a opção: Visualizar listagem de ordenhas.
  2. O sistema exibe uma lista com todos as ordenhas cadastradas até o momento.
  3. O funcionário, ao clicar em uma ordenha, poderá alterar ou excluir essa ordenha. [FA02][FA03]
  4. O caso de uso é encerrado.
    
* **[FA02] Alterar ordenha**
  
  1. O funcionário seleciona a opção: Alterar uma ordenha.
  2. O sistema exibe uma lista com todas as ordenhas disponíveis.
  3. O funcionário seleciona a ordenha que deseja alterar.
  4. O sistema exibe o formulário da ordenha preenchido.
  5. O funcionário realiza as alterações desejadas e solicita a confirmação da(s) alteração(oẽs).
  6. O sistema apresenta uma mensagem de confirmação da alteração.
  7. O caso de uso é encerrado.

* **[FA03] Excluir ordenha**

  1. O funcionário seleciona a opção: Excluir uma ordenha.
  2. O sistema exibe uma lista com todas as ordenhas disponíveis.
  3. O funcionário seleciona a ordenha que deseja excluir.
  4. O sistema solicita confirmação para a exclusão.
  5. O funcionário confirma a solicitação da exclusão.
  6. O sistema exibe uma mensagem confirmando a exclusão da ordenha.
  7. O caso de uso é encerrado.