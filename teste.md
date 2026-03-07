# Especificação de Caso de Uso - UC003 - Registrar Novos Produtos

## Código / Nome do Caso de Uso
| Código / Nome do Caso de Uso | UC003 - Registrar Novos Produtos|
|-----------------------------|--------------------------------|
| **Ator**          | Gerente |
| **Descrição**     | Neste caso de uso, o gerente registra novos produtos no sistema. Ele informa os dados do novo produto a ser cadastrado (nome, estoque, preço de custo, preço de venda) e o sistema armazena esses dados e deixa o produto disponível no sistema. |
| **Pré-condições** | Gerente precisa estar logado (*inclui UC006 - "Logar no Sistema"*), sistema precisa estar conectado ao banco de dados. |
| **Pós-condições** | Produto cadastrado e disponível no sistema |
| **Pontos de inclusão** | O passo 2 do fluxo principal inclui a execução do caso de uso (UC006 - "Logar no sistema"). |
| **Pontos de extensão** | - |
---

# Fluxo principal
| **Ações do Gerente** | **Ações do Sistema** |
|---------------|-------------|
| 1. Gerente clica na funcionalidade "Registrar Novo Produto" no menu | |
| | 2. **inclui caso de uso - UC006 - "Logar no sistema"** para garantir autenticação do gerente |
| | 3. Sistema exibe na tela um formulário de cadastro de produto |
| 4. Gerente preenche todas as informações referentes ao novo produto a ser cadastrado. |  |
| | 5. Sistema valida dados e salva produto no banco de dados. |
| | 6. Sistema exibe na tela uma mensagem de confirmação de que o produto foi devidamente cadastrado. |
---

# Fluxo Alternativo1 - Produto já existe no sistema
| **Ações do Gerente** | **Ações do Sistema** |
|---------------|-------------|
| 1. Gerente infoma nome de produto já existente | |
| | 2. Sistema valida dados e identifica que produto já existe no banco de dados. |
| | 3. Sistema exibe na tela a mensagem de que aquele produto já foi cadastrado. Exibe o botão: "Atualizar produto"|
| 4. Gerente clica em "Atualizar Produto" | |
| 5. O sistema redireciona para a página de edição do produto | |
| 6. Gerente preenche os campos e clica em "Confirmar mudanças" | |
| | 7. Sistema valida e salva dados. |
---

# Fluxo Alternativo2 - Inserção de categoria não cadastrada
| **Ações do Gerente** | **Ações do Sistema** |
|---------------|-------------|
| 1. Gerente informa uma categoria não cadastrada no formulário de cadastro de produto | |
| | 2. Sistema valida dados e identifica que categoria inserida pelo gerente não existe no sistema |
| | 3. Sistema exibe na tela a mensagem de que a categoria não está cadastrada no sistema. Exibe dois botões: "Criar nova categoria" e "Trocar de categoria" |
| 4. Gerente escolhe uma das opções: a) Escolhe Criar nova categoria →  informa nome de nova categoria ; b) Escolhe Trocar de categoria -> escolhe uma das categorias já cadastradas | |
| 5. O sistema valida e salva dados. | |
---

# Fluxo de Exceção - Falha de conexão
| **Ações do Gerente** | **Ações do Sistema** |
|---------------|-------------|
| | 1. Sistema encontra erro de conexão ao banco de dados |
| | 2. Sistema exibe na tela a mensagem "Erro ao salvar dados. Verifique sua conexão com o servidor e tente novamente." |
| | 3. Sistema encerra processo sem salvar. |

