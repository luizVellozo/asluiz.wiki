### Histórias de Usuários (Requisitos Funcionais)

Requisitos Funcionais: o que o sistema deve fazer. Por exemplo: “com o
objetivo de manter o controle de estoque, um funcionário deve registrar a
devolução quando os itens são devolvidos”.
> L. Bass, P. Clements, and R. Kazman. Software Architecture in
> Practice. Addison-Wesley, 2012

São as características ou funções que o sistema deve possuir para atender seu objetivo.
_O que se precisa ter no sistema para que alcance seus objetivo? Para que os objetivos de negócio sejam entregues aos Stakeholders._

<table>
	<tr>
		<th colspan="2">História 1. Cadastro de Livros</th>
	</tr>
	<tr>
		<th>Descrição</th>
		<td><b>Como um</b> [Funcionário]
			<b>Eu preciso</b> [Cadastrar um cadastrar um livro]
			<b>Para que eu possa</b> [Realizar empréstimos].</td>
	</tr>
	<tr>
		<th>Critério 1</th>
		<td> O sistema deve representar livros de forma única para empréstimo e relatórios.</td>
	</tr>
        <tr>
		<th>Critério 2</th>
		<td>Um livro deve ser identificado por código, nome e editora.</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2">História 2. Cadastro de Usuários</th>
	</tr>
	<tr>
		<th>Descrição</th>
		<td><b>Como um</b> [Funcionário]
			<b>Eu preciso</b> [Cadastrar usuários que pegaram livros emprestados]
			<b>Para que eu possa</b> [Realizar empréstimos].</td>
	</tr>
	<tr>
		<th>Critério 1</th>
		<td> O sistema deve representar usuários que pegaram livros emprestados na biblioteca.</td>
	</tr>
        <tr>
		<th>Critério 2</th>
		<td>Um usuário deve ser identificado pelo nome e matrícula.</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2">História 3. Cadastro de Funcionários da Biblioteca</th>
	</tr>
	<tr>
		<th>Descrição</th>
		<td><b>Como um</b> [Gestor da Biblioteca]
			<b>Eu preciso</b> [Cadastrar funcionários que liberam livros emprestados]
			<b>Para que eu possa</b> [Observar facilidade na realização dos empréstimos].</td>
	</tr>
	<tr>
		<th>Critério 1</th>
		<td> O sistema deve representar funcionário que libera livros no sistema para serem emprestados.</td>
	</tr>
        <tr>
		<th>Critério 2</th>
		<td>Um funcionário deve ser identificado pelo CPF e Nome.</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2">História 4. Cadastro de empréstimo</th>
	</tr>
	<tr>
		<th>Descrição</th>
		<td><b>Como um</b> [Funcionário]
			<b>Eu preciso</b> [Realizar empréstimos]
			<b>Para que eu possa</b> [Livros sejam emprestados].</td>
	</tr>
	<tr>
		<th>Critério 1</th>
		<td> O sistema deve informar que um empréstimo feito por um funcionário para um usuário da biblioteca foi realizado.</td>
	</tr>
        <tr>
		<th>Critério 2</th>
		<td>Um empréstimo deve conter a data de entrega, código do livro, matrícula do aluno e CPF do funcionário que fez o empréstimo.</td>
	</tr>
	</tr>
        <tr>
		<th>Critério 3</th>
		<td>Cada usuário só pode ter no máximo 3 livros emprestados ao mesmo tempo.</td>
	</tr>
</table>
<table>
	<tr>
		<th colspan="2">História 5. Consulta ao Acervo</th>
	</tr>
	<tr>
		<th>Descrição</th>
		<td><b>Como um</b> [usuário]
			<b>Eu preciso</b> [consultar livros cadastrados]
			<b>Para que eu possa</b> [verificar se determinado livro está disponível.].</td>
	</tr>
	<tr>
		<th>Critério 1</th>
		<td> Com os livros registrados deve possível consultar as informações de determinado livro.</td>
	</tr>
</table>
<table>
	<tr>
		<th colspan="2">História 6. Analise histórica dos empréstimos</th>
	</tr>
	<tr>
		<th>Descrição</th>
		<td><b>Como um</b> [Gestor da Biblioteca]
			<b>Eu preciso</b> [consultar registros de empréstimos]
			<b>Para que eu possa</b> [visualizar tendências e informações sobre empréstimos ao longo do tempo].</td>
	</tr>
	<tr>
		<th>Critério 1</th>
		<td> Com os empréstimos representados e registrados é possível analisar suas informações ao longo do tempo, sob a perspectiva de Livro, Requisitante e Funcionário que autorizou o empréstimo.</td>
	</tr>
</table>
