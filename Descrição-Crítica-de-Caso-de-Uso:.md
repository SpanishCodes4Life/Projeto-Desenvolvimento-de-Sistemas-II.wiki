# Descrição Crítica de Caso de Uso - UC2 - Cadastro de Paciente

## Código / Nome do Caso de Uso
| Código / Nome do Caso de Uso | UC002 - Cadastro de Paciente|
|-----------------------------|--------------------------------|
| **Ator**          | Recepcionista |
| **Descrição**     | A Recepcionista atende o Paciente e inicia seu cadastro no sistema para que ele possa receber atendimento. O sistema solicita as informações necessárias para o registro. A Recepcionista preenche os dados do paciente, como RG, CPF e cartão do SUS. Em seguida, o sistema valida as informações e confirma o cadastro. Após a confirmação, a Recepcionista informa ao Paciente que o cadastro foi realizado e orienta que ele aguarde para ser chamado para a triagem. |
| **Pré-condições** | A Recepcionista precisa estar logada (*inclui UC005 - "Login no Sistema"*), sistema precisa estar conectado ao banco de dados. |
| **Pós-condições** | Paciente cadastro com sucesso no Sistema. |
| **Pontos de inclusão** | O passo 2 do fluxo principal inclui a execução do caso de uso (UC005 - "Login no sistema"). |
| **Pontos de extensão** | - |
---

# Fluxo principal
| **Ações da Recepção** | **Ações do Sistema** |
|---------------|-------------|
| 1. Recepcionista seleciona a opção "Cadastro de Paciente" | |
| | 2. **inclui caso de uso - UC005 - "Login no Sistema"** para garantir autenticação da Recepcionista |
| | 3. Sistema exibe na tela um formulário de Informações de Identificação do Paciente atendido (RG, CPF ou Cartão SUS) |
| 4. Recepcionista preenche os dados requeridos, e logo em seguida confirma. |  |
| | 5. Sistema valida dados e salva as informações no Banco de Dados. |
| | 6. Sistema exibe na tela uma mensagem de confirmação de que o Paciente foi devidamente cadastrado. |
---

# Fluxo Alternativo1 - Paciente já Existe no Sistema.
| **Ações da Recepção** | **Ações do Sistema** |
|---------------|-------------|
| 1. Recepcionista insere dados de um Paciente já existente no Sistema. | |
| | 2. Sistema valida dados e identifica que o Paciente já existe no banco de dados. |
| | 3. Sistema exibe na tela a mensagem de que aquele Paciente já foi cadastrado."|
| 4. Recepcionista informa ao Paciente que já possuí um cadastro, e apenas pede para aguardar a chamada. | |
| 5. Recepcionista encerra o processo de 'Cadastro', clicando em "Cancelar" no Sistema. | |
| | 6. Sistema não salva nenhum dados dos recém-inseridos, cancela o processo atual, e aguarda a próxima tarefa.
---

# Fluxo Alternativo2 - Documento não Encontrado/Inexistente no Sistema.
| **Ações da Recepção** | **Ações do Sistema** |
|---------------|-------------|
| 1. Recepcionista seleciona a opção "Cadastro de Paciente" | |
| | 2. **inclui caso de uso - UC005 - "Login no Sistema"** para garantir autenticação da Recepcionista. |
| | 3.  Sistema exibe na tela um formulário de Informações de Identificação do Paciente atendido (RG, CPF ou Cartão SUS) |
| 4. Recepcionista preenche os dados requeridos, e logo em seguida confirma. | |
| | 5. O Sistema valida e identifica que os dados de Identificação não existem no Banco de Dados | |
| | 6. O Sistema exibe uma Tela de erro "Dados Inválidos, insira Novamente "
| 7. Recepcionista Insere novamente os dados necessários do Paciente.
| | 8. O Sistema valida novamente, e em seguida informa o mesmo erro "Dados Inválidos, insira Novamente"
| 9. Recepcionista informa ao Paciente acerca da Situação e pede para que o documento esteja Regularizado.
---

# Fluxo de Exceção - Falha de conexão
| **Ações da Recepção** | **Ações do Sistema** |
|---------------|-------------|
| | 1. Sistema encontra erro de conexão ao banco de dados. |
| | 2. Sistema exibe na tela a mensagem "Erro ao salvar dados. Verifique sua conexão com o servidor e tente novamente." |
| | 3. Sistema encerra processo sem salvar. |
