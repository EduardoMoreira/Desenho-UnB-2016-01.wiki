### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
02/05/2016|1.0|Criação do documento|Eduardo Moreira

## UC02 - MANTER TERRA

#### Descrição:
Este caso de uso descreve como o fazendeiro irá cadastrar a o tamanho de suas terras para prover de uma futura consulta, alteração e modificação do tamanho de suas terras

#### Ator principal
Fazendeiro

#### Pré-Condições
O Fazendeiro deverá estar logado.

### Fluxo de Eventos

#### Fluxo Principal
Este caso de uso é iniciado quando o funcionário seleciona a opção Terras na barra superior da página

Haverão as seguintes opções:
* Terra Plantio
* Pasto
* Piquete
* Terra Nua

Para cada uma das opções, o usuário poderá realizar:
* Listagem 
* Cadastro [FA01]
* Alteração [FA02]
* Exclusão [FA03]

1. O usuário seleciona uma das opções [Terra Plantio, Pasto, Piquete ou Terra Nua]
2. O sistema apresenta a listagem de Terras selecionada
3. O funcionário poderá alterar [FA02] ou excluir [FA03] qualquer terra da listagem
4. O caso de uso é encerrado.

#### Fluxos alternativos:

* **[FA01] Cadastro terras**
Após o passo 2 do fluxo principal, o usuário poderá selecionar a opção `Cadastrar nova Terra`:
1. O sistema solicita o preenchimento dos dados do tipo de terra selecionado. [RN01]
2. O funcionário preenche os dados e seleciona a opção `Salvar`
3. O caso de uso é encerrado.

* **[FA02] Alteração terra**
Após o passo 2 do fluxo principal, o usuário poderá selecionar a opção `Alterar`:
1. O sistema exibe o formulário do animal preenchido.
2. O funcionário realiza as alterações desejadas e solicita a confirmação da(s) alteração(oẽs).
3. O sistema apresenta uma mensagem de confirmação da alteração.
4. O caso de uso é encerrado.

* **[FA03] Exclusão terra**
Após o passo 2 do fluxo principal, o usuário poderá selecionar a opção `Excluir`:
1. O sistema solicita confirmação para a exclusão.
2. O funcionário confirma a solicitação da exclusão.
3. O sistema exibe uma mensagem confirmando a exclusão do animal.
4. O caso de uso é encerrado.
