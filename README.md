
-------------------------------------------------------------------------------------
## 📝 Título e Descrição do Enunciado.
🏢 Título
Sistema de Gerenciamento de Mensalidades Escolares(SGME)


## 📁 Enunciado do Projeto

Sistema desenvolvido para gerenciar  turmas, alunos e responsáveis financeiros de uma escola particular. 
O Sistema tem como proposta o gerenciamento financeiro da escola, através do controle do fluxo de recebimento, e a organização dos  pagamentos das mensalidades escolares.
Os dados são armazenados em um BD 'SistemaMensalidades' (já cadastrado) ou a opção de criar um novo banco de dados, o qual é atualizado a cada operação do sistema,  fazendo com que o BD esteja sempre atualizado.


1.	Cadastrar turmas
●	Código da turma;
●	Série/Ano;
●	Turno;
●	Limite de vagas;
●	Ano letivo;

2.	Cadastrar responsáveis
●	CPF;
●	Nome;
●	Telefone;
●	Email;
●	Parentesco;

3.	Cadastrar alunos
●	Matrícula (Automática);
●	Nome completo;
●	Data de nascimento;
●	Turma;
●	Responsável financeiro;
●	Curso extracurricular;



O sistema pode:
4.      Listar  Alunos
●	Listar todoa os alunos matriculados;

5.      Listar Turmas e Alunos
●	Listar todas as turmas com os respectivos alunos;

6.	Buscar aluno
●	Buscar por matrícula;
●	Buscar por turma;
●	Buscar por nome;

7.	Transferir aluno
●	Transferir aluno de uma turma para outra;

8.	Reemover aluno
●	Exclui permanentemente um aluno;

9.	Gerar mensalidades
●	Aluno (matricula);
●	Competência (mm/aaaa);
●	Data de vencimento(aaaa/mm/dd);
●	Valor pago;

10.	Listar mensalidades
●	todas os alunos com as mensalidades;
●	Todas;
●	Pendente;
●	Paga;
●	Atrasada;

11.	Registrar pagamentos
●	ID aluno;
●	Data de pagamento;
●	Forma de pagamento;

12.	Listar pagamentos
●	todas os pagamento e suas competências;

13.	Alunos inadimplentes
●	lista todos os alunos inadimplentes;

14. 	Mensalidades vencidas
●	Verificar atrasos automaticamente;
●	Atualizar status da mensalidade;


15.	Relatório geral/exportar
●	Alunos inadimplentes;
●	Mensalidades vencidas;
●	Pagamentos do mês;
●	Quantidade de alunos por turma;

16.	Tratamento de erros e exceções
●	Impedir matrícula duplicada;
●	Validar CPF;
●	Impedir pagamento com valor inválido;
●	Impedir busca inexistente gerar erro no sistema;


-------------------------------------------------------------------------------------
   O Sistema de Gerenciamento de Mensalidades Escolares está estruturado, compilando e operando com integridade referencial entre a camada de domínio, a persistência JDBC no PostgreSQL e a interface Swing.
   A arquitetura final contempla todos os dados solicitados para o projeto:
   	Encapsulamento e Tipagem Forte: Entidades de domínio protegidas com validações internas, 
	Enums tipados (CursoExtracurricular, FormaPagamento, StatusMensalidade) 
	Java records imutáveis (AlunoResumoDTO, MensalidadeRelatorioDTO, TurmaOcupacaoDTO) trafegando dados entre as camadas.
   	Herança, Agregação e Composição: Reuso de atributos e validações via Pessoa (Aluno e Responsavel), 
	Gerenciamento bidirecional de vagas entre Turma e Aluno, 
	Controle de ciclo de vida financeiro entre Aluno e Mensalidade.

   	Padrões de Projeto e Arquitetura Limpa: Uso coordenado de 
   	-Factory Method (ConnectionFactory), 
	-Builder (Mensalidades),
   	-Facade (SistemaEscolarFacade),
   	-Command (Comando e ChamarComando, além de todos as classes operacioanis), 
   	-Template Method (PainelBaseFormulario) 
   	-Exceções semânticas (RegraNegocioException, RecursoNaoEncontradoException e ValidadorUtilException).   


-------------------------------------------------------------------------------------
## 📁 Estrutura do Código
Apresentado abaixo a estrutura dos 'packages' e das 'class' adotadas nesse códigos.

SistemaMensalidadeV10.II
├── Sources Packages
│   ├── <command>
│   │     ├── BuscarAlunoComando.java
│   │     ├── CadastrarAlunoComando.java        	(Cadastro de Aluno)
│   │     ├── CadastrarResponsavelComando.java  	(Cadastro de Responsável)
│   │     ├── CadastrarTurmaComando.java  		(Cadastro de Turma)
│   │     ├── Comando.java                      	(Interface dos comandos)
│   │     ├── GerarMensalidadeComando.java		(Gerar as mensalidades)
│   │     ├── ChamarComando.java
│   │     ├── ListarAlunoComando.java			(Listar alunos)
│   │	  ├── ListarInadimplentesComando.java   	(Relatório de cobrança)
│   │     ├── ListarMensalidadesComando.java    	(Consulta geral de mensalidades)
│   │	  ├── ListarMensalidadesVencidasComando.java 	(Relatório de títulos vencidos)
│   │	  ├── ListarPagamentosMesComando.java   	(Relatório de recebimentos mensais)
│   │     ├── ListarTurmasAlunoComando.java		(Listar turmas e alunos)
│   │	  ├── RegistrarPagamentoComando.java    	(Baixa financeira)
│   │	  ├── RelatorioTerminalComando.java     	(Impressão compilada na tela e exportar) 
│   │     ├── RemoverAlunoComando.java			(Remover alunos)
│   │     └── TransferirAlunoComando.java		(Transferir aluno)
│   ├── <dao>
│   │     ├── AlunoJdbcDAO.java
│   │     ├── GenericDAO.java
│   │     ├── MensalidadeJdbcDAO.java
│   │     ├── ResponsavelJdbcDAO.java
│   │     └── TurmaJdbcDAO.java
│   ├── <database>
│   │     └── ConnectionFactory.java             	(Conexão e rotinas SQL/DAO)
│   ├── <dto>
│   │     ├── AlunoResumoDTO.java
│   │     ├── MensalidadeRelatorioDTO.java
│   │     └── TurmaOcupacaoDTO.java
│   ├── <exception>
│   │     ├── RecursoNaoEncontradoException.java
│   │     ├── RecursoNegocioException.java
│   │     └── ValidarUtilException.java               (Validação de CPF e E-mail)
│   ├── <facade>
│   │     └── SistemaEscolarFacade.java             
│   ├── <model>
│   │     ├── Aluno.java                        	(Entidade Aluno)
│   │     ├── CursoExtracurricular.java			(Enum)
│   │     ├── FormaPagamento.java			(Enum)
│   │     ├── Mensalidade.java                  	(Entidade Mensalidade)
│   │     ├── Pessoa.java                  		(Super classe)
│   │     ├── Responsavel.java                  	(Entidade Responsável)
│   │     ├── StatusMensalidade.java			(Enum)
│   │     └── Turma.java                        	(Entidade Turma)
│   ├── <service>    
│   │     ├── CalculadoraMensalidadeService.java	(Gera os valores das mensalidades)
│   │     └── ExportarRelatorioService.java		(Cria e exporta o relatório)
│   ├── <view>
│   │     ├── AplicacaoPrincipal.java              	(GUI Swing Principal em CardLayout)
│   │     ├── InterfaceVisual.java			(Janela de apresentação)
│   │     ├── PainelBaseFormulario.java
│   │     ├── PainelCadastroTurma.java
│   │     └── ComponentesPadrao.java    
│   │     
└── 





-------------------------------------------------------------------------------------
## 📁 Script SQL para o PostgreSQL (schema.sql)
Banco de dados PostgreSQL (sistema_escolar) com os 'códigos SQL', das criações da tabelas, assim como a inserção de vados para efetuar a verificação da funcionalidade.

-- =============================================================================
-- DDL DE CRIAÇÃO DO BANCO DO ZERO (CASO VÁ RECRIAR OU INSTALAR EM NOVO BANCO)
-- =============================================================================

-- 1. Tabela de Turmas
   CREATE TABLE IF NOT EXISTS turma (
      codigo VARCHAR(20) PRIMARY KEY,
      serie VARCHAR(50) NOT NULL,
      turno VARCHAR(20) NOT NULL,
      vagas INT NOT NULL CHECK (vagas > 0),
      ano_letivo INT NOT NULL
  );

-- 2. Tabela de Responsáveis Financeiros
   CREATE TABLE IF NOT EXISTS responsavel (
      id SERIAL PRIMARY KEY,
      cpf VARCHAR(14) UNIQUE NOT NULL,
      nome VARCHAR(100) NOT NULL,
      telefone VARCHAR(20),
      email VARCHAR(100),
      parentesco VARCHAR(30) NOT NULL
   );
                    
-- 3. Cria a sequência da matricula automatica do aluno
   CREATE SEQUENCE IF NOT EXISTS seq_aluno_matricula START WITH 20260001 INCREMENT BY 1;
            
-- 4. Tabela de Alunos         
    CREATE TABLE IF NOT EXISTS aluno (
      matricula VARCHAR(20) PRIMARY KEY DEFAULT nextval('seq_aluno_matricula')::text,
      nome VARCHAR(100) NOT NULL,
      data_nascimento DATE,
      turma_codigo VARCHAR(20),
      responsavel_id INT,
         curso_extracurricular VARCHAR(100) DEFAULT 'Nenhum',
      -- Relacionamentos (Foreign Keys)     
         CONSTRAINT fk_aluno_turma FOREIGN KEY (turma_codigo)
            REFERENCES turma (codigo) ON DELETE SET NULL ON UPDATE CASCADE,
         CONSTRAINT fk_aluno_responsavel FOREIGN KEY (responsavel_id)
            REFERENCES responsavel (id) ON DELETE SET NULL ON UPDATE CASCADE
   );
            
-- 5. Tabela de Mensalidades                   
   CREATE TABLE IF NOT EXISTS mensalidade (
       id SERIAL PRIMARY KEY,
      aluno_matricula VARCHAR(20) NOT NULL,
      mes_referencia VARCHAR(20) NOT NULL,
      valor NUMERIC(10, 2) NOT NULL CHECK (valor >= 0),
      valor_multa NUMERIC(10, 2) NOT NULL DEFAULT 0 CHECK (valor_multa >= 0),     
      data_vencimento DATE NOT NULL,
      status VARCHAR(20) NOT NULL DEFAULT 'PENDENTE',
      data_pagamento DATE,
      forma_pagamento VARCHAR(20),
      descricao VARCHAR(150),
      -- Relacionamento com Aluno     
         CONSTRAINT fk_mensalidade_aluno FOREIGN KEY (aluno_matricula)
            REFERENCES aluno (matricula) ON DELETE CASCADE ON UPDATE CASCADE
   );





-- =============================================================================
-- DADOS INICIAIS DE TESTE / VALIDAÇÃO
-- =============================================================================

	 Turma  Série 	    Turno    Vagas  Ano
	 '101'  '1ª Série'  'Manhã'   20,   2026 
	 '102'  '1ª Série'  'Tarde'   18,   2026 
	 '103'  '1ª Série'  'Noite'   12,   2026
	 '201'  '2ª Série'  'Manhã'   30,   2026
	 '202'  '2ª Série'  'Tarde'   40,   2026
	 '203'  '2ª Série'  'Noite'   25,   2026 
	 '301'  '3ª Série'  'Manhã'   30,   2026 
	 '302'  '3ª Série'  'Tarde'   38,   2026 
	 '303'  '3ª Série'  'Noite'   3,    2026 


	CPF		    Nome		Telefone	   Email	       Parentesco
	935 490 618 46   'Gilmar Carabajal',  '(51) 999 888 777'  'gilmar@gmail.com'   'Pai/Mãe'),
	768 028 992 13   'Kainã Machado',     '(51) 999 777 666'  'kainan@gmail.com'   'Pai/Mãe'),
	475 777 131 60   'Pedro Almeida',     '(51) 999 666 555'  'pedro@gmail.com'    'Avô/Avó'),
	660 149 159 40   'Luiz da Silva',     '(51) 999 555 444'  'dasilva@gmail.com'  'Tutor(a) Legal'

	Matricula    Nome                Turma  Vagas   Responsável
 	20260001  'Pedro Carabajal'      '101'  1  	'Nenhuma' 
	20260002  'Ana Machado' 	 '201'  2  	'Informática Básica' 
	20260003  'Paulo Carabajal'	 '301'  1  	'Nenhuma' 
	20260004  'Maria Machado'	 '102'  2  	'Informática Intemediária' 
	20260005  'Joana Dutra'		 '202'  3  	'Informática Básica' 
	20260006  'Pedro Pereira'	 '302'  1 	 'Informática Avançada' 
	20260007  'Maria de Souza'	 '103'  4	 'Nenhuma' 
	20260008  'Ana Almeida'		 '101'  3	 'Informática Intemediária' 
	20260009  'José Carvalho'	 '101'  2	 'Nenhuma' 
	20260010  'Antônio Vargas'	 '201'  1	 'Informática Avançada' 


