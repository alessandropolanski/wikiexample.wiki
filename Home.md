# Integra - Documentação Técnica

O Integra é uma API Rest desenvolvida em NodeJS que permite a integração com diversos sistemas, proporcionando uma comunicação simplificada e segura entre as aplicações. Esta documentação descreve como utilizar a API, além de apresentar uma visão geral de sua arquitetura e das tecnologias utilizadas.

## Tecnologias utilizadas

O Integra foi desenvolvido utilizando as seguintes tecnologias:

- NodeJS - Plataforma de desenvolvimento backend
- Express - Framework para criação de APIs Rest
- Sequelize - ORM utilizado para o acesso ao banco de dados
- MySQL - Banco de dados relacional

## Arquitetura MVC

A arquitetura do Integra é baseada no padrão MVC (Model-View-Controller), que separa as responsabilidades de cada componente da aplicação. O modelo é responsável por acessar e manipular os dados do banco de dados, a visualização é responsável por exibir as informações para o usuário final e o controlador é responsável por receber as requisições HTTP e orquestrar as operações necessárias para atender a essas solicitações.

O controlador é a camada mais importante da aplicação, pois é responsável por gerenciar todas as requisições recebidas pela API. O controlador é definido para cada rota da aplicação, o que permite o acesso a qualquer dado de banco de dados.

## Uso da API

A API do Integra é construída seguindo as práticas recomendadas para criação de APIs Restful. Todas as operações são realizadas através de requisições HTTP, utilizando os métodos GET, POST, PUT e DELETE.

### Autenticação

Atualmente o produto Integra não necessita de Autenticador para sua utilização porém é algo que pode e deve ser alterado futuramente.

### Recursos disponíveis

O Integra disponibiliza os seguintes recursos:

- Usuários: permite a criação, leitura, atualização e exclusão de usuários do sistema.
- Clientes: permite a criação, leitura, atualização e exclusão de clientes do sistema.
- Produtos: permite a criação, leitura, atualização e exclusão de produtos do sistema.

## Exemplos de uso

Para a utilização da API do Integra, é necessária a criação de um controller para gerenciar sua aplicação como explicado anteriormente.

### Exemplo de Controller para Buscar Agendamentos

O exemplo abaixo demonstra como criar um controller para realizar a busca de agendamentos a partir do código de uma pessoa física:

```
exports.BuscaAgendamento = async (req, res) => {
	data = req.body;

	let tableData

	tableData = await Agenda.findAll({
		attributes: ['id_agenda', 'cdPessoaFisica', 'dt_agenda', 'data_consulta', 'hora_consulta', 'nome_paciente', 'nome_medico', 'especialidade'],
		where: {
			cdPessoaFisica: data.cdPessoaFisica
		}
	}, { raw: true })

	if (tableData) {
		var mytable = []

		tableData.forEach(conversation => {
			mytable.push({
				id_agenda: conversation.id_agenda,
				cdPessoaFisica: conversation.cdPessoaFisica,
				dt_agenda: conversation.dt_agenda,
				data_consulta: conversation.data_consulta,
				hora_consulta: conversation.hora_consulta,
				nome_paciente: conversation.nome_paciente,
				nome_medico: conversation.nome_medico,
				especialidade: conversation.especialidade,
			});
		})
		res.status(200).send({ success: true, result: mytable }).end();
	} else {
		res.status(500).send({ success: false, result: "Agendamento não encontrado para este telefone" }).end();
	}
}
```

### Exemplo de Utilização do Router com o Controller 

`router.get("/buscaAgendamento", demoinova.BuscaAgendamento);`


Lembre-se de que é importante adaptar o código de acordo com as necessidades do seu projeto, e que este exemplo é apenas uma sugestão. Caso tenha alguma dúvida ou sugestão, não hesite em entrar em contato com a equipe de desenvolvimento.

A seguir, são apresentados alguns exemplos de uso da API:

- Listar todos os agendamentos cadastrados:

`GET **IP DO SEU SERVIDOR**/buscaAgendamento`

```
{
"id_agenda":"1"
"cdPessoaFisica":"000000000"
"dt_agenda":"01/01/0000"
"data_consulta":"01/01/0000"
"hora_consulta":"14:00:00"
"nome_paciente":"Exemplo Nome"
"nome_medico":"Exemplo Nome"
"especialidade":"Exemplo Especialidade"
}
```

- Criar um novo agendamento:

`POST **IP DO SEU SERVIDOR**/criaAgendamento`

```
{
"nome": "João da Silva",
"email": "joao.silva@gmail.com",
"telefone": "(11) 1234-5678"
}
```

- Atualizar um agendamento existente:

`PUT **IP DO SEU SERVIDOR**/alteraAgendamento`

```
{
"nome": "Produto atualizado",
"descricao": "Nova descrição do produto"
}
```

## Configuração do Integra

1. Acesse o [GIT do Integra](https://gitlab-soft.softmarketing.com.br/softinova/servidor185-acc/-/tree/main/acc/integra) e clone o repositório para seu servidor.
2. Por padrão o Integra está configurado para porta 3021, que no **Nginx**, com o proxy reverso, se encontra na porta 86
3. Utilize o comando `pm2 start index.js` na pasta raiz do projeto. Em seguida, utilize o comando `pm2 save` para salvar as alterações no ambiente do PM2

Para verificar o log do Integra em tempo de execução utilize o comando `pm2 log Integra` ou `pm2 log (ID do Integra)`, caso não saiba qual o ID do Integra, utilize o comando `pm2 list`.


## Considerações finais

O Integra é uma API Rest eficiente e segura, desenvolvida em NodeJS e seguindo as melhores práticas de criação de APIs Restful. Com esta documentação, é possível entender a arquitetura do sistema e como utilizá-lo em seus projetos. Caso tenha alguma dúvida ou sugestão, entre em contato com a equipe de desenvolvimento.