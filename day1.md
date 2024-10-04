# Day 1
## Docker

Docker é uma ferramenta de contêiner que se propõe a copiar as dependências de sua aplicaçào para conseguir utilizar em qualquer outra máquina, tendo o objetivo de facilitar a utilização. Há diversas vantagens em relação a utilizar VM (virtual machine) que seria a economia de memória e recursos utilizados. Para melhor aproveitamento é necessário que a máquina hosting esteja na mesma versão que o Windows server que está sendo disponibilizado.

## Faker

Faker é um gerador de massas dinâmicas utilizado para execução de automatização de códigos. Para executar o faker é necessário além de criar uma pasta específica para dividir os códigos com faker, pode criar uma pasta voltada a isso, após isso você irá instalar suas dependências escrevendo ```npm install --save-dev @faker-js/faker``` no seu terminal dentro da pasta. Assim você poderá utilizar livremente de suas funcionalidades utilizando ```const { faker } = require('.lib/node_modules/@faker-js/faker/locale/pt_BR');``` que está usando um arquivo js que está indo em um arquivo chamado 'lib' (você poderia ter nomeado de outra forma sua pasta por exemplo) e passa o node modules que se cria após passar executar a instalação das dependências. pois o k6 utiliza de CommonJS em seu sistema de módulos. Para conseguir utilizar um json de massas dinâmicas você pode passar um comando de fs que é nativo do javascript para criação de um arquivo json com a massa que você passou dentro do seu código importando o fs ```const fs = require('fs')``` e escrevendo ao final do arquivo:
```fs.writeFileSync('nome.json', JSON.stringify(nomeObjeto, null, 2), error => {
	if(error) {
		console.error(error)
	}
})
```
E para gerar sua massa, basta rodar o seu código com ```node nomeArquivo.js``` que irá gerar um arquivo json e você irá poder utilizá-lo.

### Criar objetos para padronizar
Para padronizar meus arquivos, devo criar um objeto que contenha os meus conteúdos. Vindo para a realidade utilizada na API de "cinema" poderia criar uma massa dinâmica para "movies" e criar um objeto chamado 'movies'.

### forEach
Ele irá percorrer um array e selecionar eles, se por acaso eu queira salvar o id de um usuário em cada teste que eu executar, eu posso armazenar todos os id's em uma array por meio do ```const ids = response.map(item => item._id)``` onde ele irá ver em response todos os 'id' e armazená-los em 'ids' e assim para utilizar dos ids eu posso criar um:
```ids.forEach(id => {
	const res = baseRest.delete(ENDPOINTS.USER_ENDPOINT + `/${id}`)'})
```
assim o forEach irá percorrer em ids os _id e usar apenas um deles.<br>
Para executar por linha de comando a quantidade de usuários que você queira gerar, basta substituir no arquivo a quantidade por ```const quantidade = process.argv[2] || 1;``` e no terminal passar 'node nomedoarquivo.js 100' e irá substituir por 100 quantidades.
