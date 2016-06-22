### **Versão 0.1**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
21/06/2016|0.1|Criação do documento|Omar Junior

## UC01 - MANTER VACINA

#### Descrição:
Esse caso de uso é destinado ao funcionário que ao utilizar a aplicação poderá desfrutar de cadastrar, alterar, visualizar e excluir vacinas.

#### Ator principal
Funcionário

### Fluxo de Eventos

#### Fluxo Principal
Este caso de uso é iniciado quando o funcionário escolhe a opção de cadastrar vacina.

Nesta página haverão as seguintes opções:
* Cadastrar vacina
* Visualizar listagem de vacinas [FA01]
* Alterar vacina [FA02]
* Excluir vacina [FA03]

  1. O funcionário seleciona a opção: Cadastrar nova vacina.
  2. O sistema solicita o preenchimento dos dados da vacina. [RN01]
  3. O funcionário preenche os dados da vacina.
  4. O sistema faz validação dos preenchidos. [FE01]
  5. O funcionário solicita a confirmação do cadastro da vacina.
  6. O sistema apresenta uma mensagem de confirmação do cadastro.
  7. O caso de uso é encerrado.

#### Fluxos alternativos:

* **[FA01] Visualizar listagem de vacinas**

  1. O funcionário seleciona a opção: Visualizar listagem de vacinas.
  2. O sistema exibe uma lista com todos as vacinas cadastradas até o momento.
  3. O funcionário, ao clicar em uma vacina, poderá alterar ou excluir essa vacina. [FA02][FA03]
  4. O caso de uso é encerrado.
    
* **[FA02] Alterar vacina**
  
  1. O funcionário seleciona a opção: Alterar uma vacina.
  2. O sistema exibe uma lista com todas as vacinas disponíveis.
  3. O funcionário seleciona a vacina que deseja alterar.
  4. O sistema exibe o formulário da vacina preenchido.
  5. O funcionário realiza as alterações desejadas e solicita a confirmação da(s) alteração(oẽs).
  6. O sistema apresenta uma mensagem de confirmação da alteração.
  7. O caso de uso é encerrado.

* **[FA03] Excluir vacina**

  1. O funcionário seleciona a opção: Excluir uma vacina.
  2. O sistema exibe uma lista com todas as vacinas disponíveis.
  3. O funcionário seleciona a vacina que deseja excluir.
  4. O sistema solicita confirmação para a exclusão.
  5. O funcionário confirma a solicitação da exclusão.
  6. O sistema exibe uma mensagem confirmando a exclusão da vacina.
  7. O caso de uso é encerrado.