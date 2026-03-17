## Descrição da Modelagem de Classe
#### Feito por: Joel
<img width="100" height="100" alt="jotttttaaaaa" src="https://github.com/user-attachments/assets/efde9503-f6e9-452c-a523-c9758087450c" />

>  Eu analise o Padrão de Análise do Ecommerce demonstrado em sala de aula, principalmente na Classe Conceitual do Prontuário, onde cada paciente possui seus dados médicos registrados para o sistema, sendo acessados pelo médico em uma Consulta.

* A GerarSenha(UC1) foi pensada para melhor Usuabilidade, um QRCode que identifica cada Posto de Saúde, é mais prático para os Usuários da geração Atual.

* O Cadastro de Cliente(UC2) foi implementado na classe de Dominio com uma linha de Atendimento entre Paciente e Recepcionista após identificação do Posto de Saúde, assim posteriormente um cadastro é criado para o Sistema, onde a Classe Prontuário, é fluxo dos dados do Paciente, tendo acesso apenas os médicos e Enfermeiros, e o Paciente pelo Sistema.

* As Classes Triagem(UC3) e Consulta(UC4) seguem a mesma ideia, que são processos que os Profissionais realizam que atualizam o Prontuário com os dados de Tratamento, na triagem o Enfermeiro chama pela senhaFila, que o paciente foi registrado na Fila, assim iniciando a Triagem.
Já na Consulta o Médico apenas chama pelo nome do Paciente no Prontuário, assim sendo mais direto, sem requerimento de senha para espera, no final da Consulta, o médico pode marcar mais exames, receitas, ou outra consulta de retorno, posteriormente atualizando a ficha de Prontuário do Paciente.

<img width="1561" height="1081" alt="ClasseDominioIdeias drawio" src="https://github.com/user-attachments/assets/cf1460d8-7a33-4a58-9c43-32bedd8e1482" />
