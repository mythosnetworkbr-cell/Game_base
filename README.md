# NYX CITY ROLEPLAY

GameMode SA-MP 0.3.7 / open.mp em Pawn.

## Estrutura
- `gamemodes/nyx_roleplay.pwn`: núcleo principal.
- `pawno/include/nyx_*.inc`: módulos de contas, empregos, organizações, propriedades, mundo e interface.
- Persistência SQLite em `scriptfiles/nyx_accounts.db`.
- Compilação automática pelo GitHub Actions.

## Empregos disponíveis
Taxista, Entregador, Caminhoneiro, Lixeiro, Motorista de Ônibus, Pescador, Agricultor, Mecânico Civil, Repórter, Construção/Obra, Minerador, Frentista, Gasista e Motoboy.

## Comandos principais
`/empregos` escolhe uma profissão; `/trabalhar` inicia a rota; `/concluir` paga somente após alcançar o checkpoint; `/status` mostra dados do personagem; `/ajuda` lista comandos.

## Compilação
O workflow `.github/workflows/build-nyx-gamemode.yml` compila o Pawn e empacota a versão Linux. O servidor precisa dos plugins e includes declarados no pacote. Configure uma senha RCON forte em `server.cfg` antes de publicar.
