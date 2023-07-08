No HyperSpigot há uma nova forma mais eficiente de criar comandos, ela é praticamente um fork incorporado do [spigot-command-api](https://github.com/ashtton/spigot-command-api).

## Como criar comandos
Para criar comandos utilizando a API do HyperSpigot veja a própria wiki da original [clicando aqui](https://github.com/ashtton/spigot-command-api/blob/master/README.md).

## Como registrar
A única diferença da API no HyperSpigot é que você não registra os comandos pela CommandHandler (inclusive ela deve ser deletada em breve), mas sim pela própria classe Bukkit.