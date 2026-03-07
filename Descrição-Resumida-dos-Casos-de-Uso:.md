# Descrição de Caso de Uso Resumido
## Iniciar Sistema (UC1)

### Ator: Administrador do Sistema.

#### Resumo: O Administrador do Sistema inicia a plataforma para permitir sua utilização pelos demais usuários. Para isso, ele seleciona a opção “Iniciar Sistema”. Em seguida, o sistema solicita sua credencial de identificação para acesso às funcionalidades de alto nível. Após o Administrador inserir corretamente sua chave de identificação, o sistema realiza a verificação das credenciais e, sendo válidas, o sistema é inicializado com sucesso.

## Cadastro de Paciente (UC2)

### Atores: Recepcionista e Paciente.  

#### Resumo: A Recepcionista atende o Paciente e inicia seu cadastro no sistema para que ele possa receber atendimento. O sistema solicita as informações necessárias para o registro. A Recepcionista preenche os dados do paciente, como RG, CPF e cartão do SUS. Em seguida, o sistema valida as informações e confirma o cadastro. Após a confirmação, a Recepcionista informa ao Paciente que o cadastro foi realizado e orienta que ele aguarde para ser chamado para a triagem.

## Caso de Uso: Triagem (UC3)

### Atores: Enfermeiro e Paciente.

### #Resumo: O Enfermeiro inicia o processo de triagem no sistema. O sistema informa qual é o próximo paciente a ser chamado. Após chamar o paciente, o Enfermeiro realiza um atendimento inicial, avaliando os sintomas e o estado geral de saúde. Em seguida, o Enfermeiro classifica o nível de risco do paciente e registra os sintomas e informações da avaliação no sistema. Após inserir os dados, o Enfermeiro finaliza a triagem selecionando a opção “Finalizar”, e o sistema salva as informações registradas e encerra o processo de triagem.