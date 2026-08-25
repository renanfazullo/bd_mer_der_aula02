# Projeto: Plano de Saúde Veterinário

![MER DER Conceitual](./mer_der_conceitual.png)
![MER DER Lógico](./mer_der_logico.png)

## Dicionário de Dados

|Entidade|Atributo|Tipo|Tamanho|Descrição|
|-|-|-|-|-|
|Cliente|id_cliente|int	|11|Chave primária do cliente|
|Cliente|nome| varchar|60|Nome completo do dono do pet|
|Cliente|	cpf|	varchar|	15|	CPF do cliente|
|Cliente|	telefone|	varchar|	14|	Telefone de contato|
|Cliente|	email|	varchar|	80|	E-mail do cliente|
|Cliente|	endereco|	varchar|	120|	endereço do cliente|
|Animal|	id_animal|	int|	11|	chave primária do animal|
|Animal|	id_cliente|	int|	11|	chave estrangeira do cliente|
|Animal|	id_plano|	int|	11|	chaves estrangeira do plano|
|Animal|	nome| 	varchar|	60|	nome do animal|
|Animal|	especie|	varchar|	30|	espécie do animal|
|Animal|	raca|	varchar|	40|	raça do animal|
|Animal| data_nasc|	date|	-| data de nascimento do animal|
|Plano|	id_plano|	int| 11|	chave primária do plano|
|Plano|	nome| 	varchar|	60|	nome do plano|
|Plano|	tipo|	varchar|	30|	tipo do plano|
|Plano|	valor_mensal|	decimal|	10,2|	valor mensal do plano|
|Plano|	cobertura|	varchar|	150|	descrição da cobertura|
|Veterinário|	id_veterinario|	int|	11|	chave primária do veterinário|
|Veterinário|	nome|	varchar|	60|	nome do veterinário|
|Veterinário|	cmrv|	varchar|	20|	registro profissional|
|Veterinário|	especialidade|	varchar|	50|	especialidade do veterinário|
|Veterinário|	telefone|	varchar|	15|	telefone de contato|
|Consulta|	id_consulta|	int|	11|	chave primaria da consulta|
|Consulta|	id_animal|	int|	11|	chave estrangeira do animal|
|Consulta|	id_veterinario|	int| 	11|	chaves estrangeira do veterinário|
|Consulta|	data|	date|	-|	data da consulta|
|Consulta|	hora|	time|	-|	horario da consulta|
|Consulta|	descricao|	varchar| 200|	descrição da consulta|
|Consulta|	valor|	decimal|	10,2|	valor da consulta|



## Dados de teste em CSV
- [cliente.csv](./cliente.csv)
- [animal.csv](./animal.csv)
- [consulta.csv](./consulta.csv)
- [plano.csv](./plano.csv)
- [veterinario.csv](./veterinario.csv)
