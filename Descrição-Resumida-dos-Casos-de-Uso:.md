# Descrição de Caso de Uso Resumido
## Iniciar Sistema (UC1)

### Ator: Administrador do Sistema.

#### Resumo: O Administrador do Sistema inicia a plataforma para permitir sua utilização pelos demais usuários. Para isso, ele seleciona a opção “Iniciar Sistema”. Em seguida, o sistema solicita sua credencial de identificação para acesso às funcionalidades de alto nível. Após o Administrador inserir corretamente sua chave de identificação, o sistema realiza a verificação das credenciais e, sendo válidas, o sistema é inicializado com sucesso.

## Cadastro de Paciente (UC2)

### Atores: Recepcionista e Paciente.  

#### Resumo: A Recepcionista atende o Paciente e inicia seu cadastro no sistema para que ele possa receber atendimento. O sistema solicita as informações necessárias para o registro. A Recepcionista preenche os dados do paciente, como RG, CPF e cartão do SUS. Em seguida, o sistema valida as informações e confirma o cadastro. Após a confirmação, a Recepcionista informa ao Paciente que o cadastro foi realizado e orienta que ele aguarde para ser chamado para a triagem.

## Caso de Uso: Triagem (UC3)

### Atores: Enfermeiro e Paciente.

#### Resumo: O Enfermeiro inicia o processo de triagem no sistema. O sistema informa qual é o próximo paciente a ser chamado. Após chamar o paciente, o Enfermeiro realiza um atendimento inicial, avaliando os sintomas e o estado geral de saúde. Em seguida, o Enfermeiro classifica o nível de risco do paciente e registra os sintomas e informações da avaliação no sistema. Após inserir os dados, o Enfermeiro finaliza a triagem selecionando a opção “Finalizar”, e o sistema salva as informações registradas e encerra o processo de triagem.

## Caso de Uso: Consulta (UC4)

### Atores: Médico e Paciente.

#### Resumo: O Médico inicia a consulta no sistema. O sistema informa qual paciente deve ser atendido, considerando a prioridade da fila, baseada no nível de risco, idade e sintomas. O Médico chama o paciente para a sala e realiza uma avaliação dos sintomas e do estado de saúde. Com base na análise, o Médico pode prescrever medicamentos ou, em casos mais graves, encaminhar o paciente para exames em outro hospital para uma avaliação mais detalhada. Em seguida, o Médico registra no sistema as informações da prescrição ou encaminhamento. O sistema valida e confirma os dados registrados, e o Médico finaliza a consulta.

## Caso de Uso: Login no Sistema (UC5)

### Atores: Usuário do Sistema (Administrador, Recepcionista, Enfermeiro ou Médico).

#### Resumo: Antes de realizar qualquer ação ou inserir dados no sistema, o Usuário deve realizar o login informando suas credenciais de acesso. O sistema verifica as informações fornecidas e identifica o nível de acesso do usuário. De acordo com esse nível, o sistema libera apenas as funcionalidades permitidas para aquele tipo de usuário.

## Caso de Uso: Finalizar Sistema (UC6)

### Ator: Administrador do Sistema.

#### Resumo: Ao final do período de funcionamento, o Administrador do Sistema realiza o processo de encerramento para permitir manutenções e backups. Para isso, ele seleciona a opção “Finalizar Sistema”. O sistema solicita sua credencial de identificação para confirmar o acesso à funcionalidade de alto nível. Após o Administrador inserir corretamente sua chave de identificação, o sistema verifica as credenciais e realiza o encerramento do sistema.