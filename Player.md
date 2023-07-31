A classe Player do Spigot sofreu grandes mudanças, trazendo novas funções que antes na API 1.8 era necessário NMS.
## Player#getPing()
Recupera o ping do jogador.
## Player#sendActionBar(String: message)
Envia uma action bar para o player.
## PlayerContainer
Armazene informações do jogador facilmente [(acesse a página Player Container na wiki para saber mais)](https://github.com/hyper-mc/HyperSpigot-API/wiki/Player-Container).
## Player#getBungeeUUID()
Recupera o UUID do player na visão do proxy. (retorna null se não houver)
## Player#getRole()
Retorna o cargo do Player (pode retornar null se o bungee não estiver conectado)
## Player#getParty()
Retorna a party do Player (pode retornar null se não estiver presente em nenhuma)
## Player#getTeamManager()
Retorna o gerenciador de Team do Player
## Player#getLevel(String: key)
Retorna o nível do usuário (pode ser usado para definir níveis em minigames por exemplo)