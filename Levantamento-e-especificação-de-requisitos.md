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

### Segurança 🔒

* Toda utilização requer autenticação do usuário. 

* O Sistema foi projetado em conformidade com a LGPD - [LEI Nº 13.709, DE 14 DE AGOSTO DE 2018,](http://legislacao.planalto.gov.br/legisla/legislacao.nsf/Viw_Identificacao/lei%2013.709-2018?OpenDocument) 

* Os dados pessoais dos usuários são coletados apenas quando necessários (princípio da finalidade e necessidade) 

* Informações sensíveis (como dados de saúde) são protegidas com controle de acesso e criptografia 

* Apenas usuários autorizados (ex: profissionais de saúde) podem acessar os dados. 

* Todo QRCode escaneado é destinado a um único posto de Saúde, autenticado pela Secretaria Municipal de Saúde, para evitar furtos de dados. 

### Usabilidade ♿

_Fatores Humanos (Sistema de Atendimento SUS)_

_O paciente será capaz de visualizar claramente as informações no aplicativo e nos painéis da unidade de saúde do Sistema único de Saúde (SUS). Dessa forma:_

* O texto deve ser facilmente visível tanto no celular quanto em monitores da unidade. Incluindo mesmo com a distância. 

* Informações importantes como senha, posição na fila e tempo estimado devem ser destacados. 

* Velocidade, facilidade de uso e funcionamento sem erros são essenciais, pois o paciente deseja ser atendido rapidamente. Um sistema lento e confuso pode gerar insatisfação e atrasos no atendimento. 

 

_O paciente nem sempre estará de olho para o celular ou para painel. Então:_ 

* O sistema de emitir alertas sonoros no painel ao chamar a senha. 

* O aplicativo deve enviar notificações e vibração quando o atendimento estiver próximo. 

### Confiabilidade 🤝

**Facilidade de recuperação** 

Em caso de falhas no sistema (queda de internet, erro no servidor), o sistema deve continuar funcionando de forma local sempre que possível. Exemplo: 

* Manter a fila de atendimento ativa mesmo offline. 

* Sincronizar as informações automaticamente quando a conexão for restabelecida. 

* Armazenar temporariamente os dados do paciente. 

_O sistema deve evitar perda de dados, garantindo que:_ 

* Senhas geradas não sejam perdidas. 

* Informações de triagem e consulta sejam salvas corretamente. 

### Desempenho 📈

* Gerar senha em poucos segundos. 

* Atualizar a fila de atendimento em tempo real. 

* Exibir o tempo estimado de espera de forma imediata. 

* Sistema deve suportar grande número de usuários simultaneamente, principalmente em horário de pico nas unidades. 

* O tempo de resposta para ações críticas (como chamada de senha, atualização de fila e registro de triagem) deve ser inferior a alguns segundos na maioria dos casos. 

## Requisitos Funcionais

| ID | Requisito | Prioridade | 
|----------|----------|----------|
| RF01   | O sistema deve permitir que o paciente scaneie o QR Code da unidade para identificações automáticas. | Valor 3  | 
| RF02   | O sistema deve permitir a geração de senha (normal ou preferencial).   | Valor C  |
| RF03   | O sistema deve exibir a chamada de senhas no painel da unidade.   | Valor C  |
| RF04   | O sistema deve exibir a posição do paciente na fila.   | Valor C  |
| RF05   | O sistema deve informar o tempo estimado de espera.   | Valor C  |
| RF06   | O sistema deve notificar o paciente quando o atendimento estiver próximo.   | Valor C  |
| RF07   | O sistema deve permitir que a recepcionista cadastre os dados do paciente.   | Valor C  |
| RF08   | O sistema deve permitir que o enfermeiro registre a triagem e classifique o risco. | Valor C  |
| RF09   | O sistema deve organizar a fila com base na prioridade (urgência e preferencial).   | Valor C  |
| RF10   | O sistema deve permitir que o médico registre a consulta, receitas e encaminhamentos.   | Valor C  | 

## Requisitos Não Funcionais

| ID | Requisito | Prioridade | 
|----------|----------|----------|
| RNF01   | O sistema deve possuir interface simples e intuitiva  | Valor 3  | 
| RNF02   | O sistema deve emitir alertas sonoros e visuais. | Valor C  |
| RNF03   | O sistema deve gerar senha em poucos segundos ( ex: 1 segundo)  | Valor C  |
| RNF04   | O sistema deve atualizar a fila em tempo real.    | Valor C  |
| RNF05   | O sistema deve continuar operando mesmo em caso de falhas    | Alta  |
| RNF06   | O sistema deve evitar perda de dados dos pacientes  | Alta |
| RNF07   | O sistema deve proteger os dados do paciente.    | Alta  |
| RNF08   | O sistema deve exigir login de acesso para os funcionários.   | Médio  |

# Regras de Negócio

| ID | Regra | Mutabilidade | Fonte |
|----------|----------|----------|----------|
| 1   | O paciente deve fazer login no aplicativo usando e-mail e senha antes de acessar os serviços.   | Baixa. Padrão de segurança. | Definição do sistema.   |
| 2  | O paciente pode gerar uma senha digital remotamente pelo aplicativo quando chegar à unidade.   | Média. Pode variar por unidade.   | Política da unidade  |
| 3  | O paciente deve escolher o tipo de atendimento (normal ou preferencial) ao gerar a senha.   | Baixa. Regra padrão.   | Definição do sistema  |
| 4 | Pacientes preferenciais (idosos, gestantes, deficientes) terão prioridade automaticamente na fila.   | Baixa. Definida por lei. | Legislação brasileira. |
| 5  | O sistema deve exibir a posição do paciente na fila em tempo real no aplicativo.   | Média. Depende da tecnologia.   | Requisito do sistema.   |
| 6  | O aplicativo deve enviar notificações quando o paciente estiver próximo de ser atendido.  | Média. Pode variar.   | Definição do sistema   |
| 7  | O paciente pode acompanhar o tempo estimado de espera pelo aplicativo.   | Média. Pode variar conforme cálculo.   | Requisito do sistema   |
| 8  | O atendimento seguirá a classificação de urgência definida na triagem presencial.   | Baixa. Protocolo médico.   | Protocolo de triagem   |
| 9  | O sistema deve permitir cancelamento da senha pelo paciente antes do atendimento.   | Alta. Pode variar.   | Política da unidade   |
| 10  | Em caso de falha de conexão, o sistema deve manter os dados e sincronizar posteriormente.   | Média. Técnica.   | Requisito técnico   |
