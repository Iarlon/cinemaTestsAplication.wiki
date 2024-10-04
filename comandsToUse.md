# Comandos usados constantemente
Math.floor(): Basicamente o que eu passar nele eu irei arredondar para o valor decimal abaixo. ex: 10.9 = 10 / 10.1 = 10.
Math.random(): Ele pega um número entre 0 e 1 e retorna qualquer número entre 0 e 1 exceto o 1, ele exclui o 1. ex 1: Math.random() * 10 = 9.120... / ex 2: Math.floor(Math.random * 10) = O random retorna 9.120... e será arredondado para 9.<br>
```const ids = response.map(item => item._id)``` onde ele irá ver em response todos os 'id' e armazená-los em 'ids' e assim para utilizar dos ids eu posso criar um:
```ids.forEach(id => {
	const res = baseRest.delete(ENDPOINTS.USER_ENDPOINT + `/${id}`)'})
```