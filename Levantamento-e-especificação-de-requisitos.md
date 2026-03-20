# Especificação Suplementar 

## Introdução.


## Histórico de Revisões
| Versão | Data | Descrição | Autor |
|----------|----------|----------|----------|
| Minuta da concepção   | 08/03/2026   | Primeira minuta. A ser refinada, principalmente durante a elaboração.   | Giulianna e Joel  |
| Documentação  | 18/03/2026 | Descrição Resumida dos Casos de Uso previamente feitos + Critérios de Segurança   | Joel  |
| Documentação   | 19/03/2026   | Critérios de Usuabilidade, Confiabilidade e Desempenho + Lista de Requisitos Funcionais   | Giulianna  |
| Documentação   | 20/03/2026   | Lista de Requisitos Não Funcionais + Regras de Negócio   | Giulianna  |

### _Descrição de Caso de Uso Resumido._ 

| **Caso de Uso** | **Atores Envolvidos** | **Descrição** |
|----------|----------|----------|
| Gerar Senha de Atendimento (UC1)   | Paciente   | Paciente chega no Posto/UPA/Hospital abre o aplicativo do Sistema Único de Saúde e scaneia o QR Code da unidade para que o sistema identifique automaticamente o Estado, Cidade, Unidade que se encontra. Logo, o paciente seleciona o botão de senha e escolhe o tipo de atendimento ( normal ou preferencial) . O sistema então gera senha e registra o paciente na fila de atendimento.   | 
| Cadastro de Paciente (UC2)   | Paciente e Recepcionista   | A Recepcionista atende o Paciente e inicia seu cadastro no sistema para que ele possa receber atendimento. O sistema solicita as informações necessárias para o registro. A Recepcionista preenche os dados do paciente, como RG, CPF e cartão do SUS. Em seguida, o sistema valida as informações e confirma o cadastro. Após a confirmação, o sistema armazena os dados do paciente no banco de dados e o encaminha para fila de triagem.   | 
| Triagem (UC3) | Enfermeiro(a) e Paciente   | O Enfermeiro inicia o processo de triagem no sistema. O sistema informa qual é o próximo paciente a ser atendido. Após chamar o paciente, o Enfermeiro realiza um atendimento inicial, avaliando os sintomas e o estado geral de saúde. Em seguida, o Enfermeiro define a classificação de urgência (Verde: Nada urgente - Amarelo: Pouco urgente - Vermelho: Muito urgente - Roxo: Emergência) do paciente e registra os sintomas e informações da avaliação no sistema. Após inserir os dados, o Enfermeiro finaliza a triagem selecionando a opção “Finalizar”, e o sistema salva as informações registradas no banco de dados e encerra o processo de triagem.  |
| Consulta(UC4)   | Médico e Paciente   | O Médico inicia a consulta no sistema. O sistema informa qual paciente deve ser atendido, considerando a prioridade da fila baseada na classificação de risco definida na triagem. O Médico chama o paciente para a sala e realiza uma avaliação dos sintomas e do estado de saúde. Com base na análise, o Médico pode prescrever medicamentos ou, em casos mais graves, encaminhar o paciente para exames em outro hospital para uma avaliação mais detalhada. Em seguida, o Médico registra no sistema as informações da prescrição ou encaminhamento. O sistema valida e confirma os dados registrados, e o Médico finaliza a consulta.   | 
| Login no Sistema(UC5)   | Usuário do Sistema (Administrador, Paciente, Recepcionista, Enfermeiro ou Médico)   | Antes de realizar qualquer ação ou inserir dados no sistema, o Usuário deve realizar o login informando suas credenciais de acesso. O sistema verifica as informações fornecidas e identifica o nível de acesso do usuário. De acordo com esse nível, o sistema libera apenas as funcionalidades permitidas para aquele tipo de usuário.   | 