<img width="491" height="931" alt="DiagramaArq3 drawio" src="https://github.com/user-attachments/assets/08d42713-d467-4e6f-9532-57dee6e3c640" />

# Explicando o Diagrama:

* Na **Camada de Apresentação** estão localizadas as interfaces gráficas do sistema, responsáveis pela interação com os usuários. O sistema possui uma interface destinada ao Paciente, utilizada para geração de senha e acompanhamento do atendimento, além de interfaces voltadas aos profissionais de saúde, permitindo acesso às funcionalidades de cadastro, consulta e triagem.

***

* Na **Camada de Aplicação** encontram-se os controllers responsáveis por controlar o fluxo das funcionalidades do sistema. Cada controller recebe as ações realizadas pelas interfaces e encaminha as operações para a camada de negócio. Por exemplo, o AtendimentoController gerencia o processo de identificação do posto de saúde e geração da senha de atendimento do paciente, utilizando os serviços apropriados da aplicação.

***

* Na **Camada de Negócio** estão os services responsáveis pelas regras de negócio do sistema. Esses componentes realizam validações, processamento de informações e coordenação das operações necessárias antes do acesso à persistência. Como exemplo, o ConsultaService permite que médicos acessem dados dos pacientes e informações relacionadas às consultas agendadas.

***

* Na **Camada de Persistência** encontram-se os objetos DAO, responsáveis pelo acesso e manipulação dos dados armazenados pelo sistema. Componentes como FilaDAO, PostoDAO, PacienteDAO e ConsultaDAO realizam operações de armazenamento, consulta e atualização das informações utilizadas pela aplicação.