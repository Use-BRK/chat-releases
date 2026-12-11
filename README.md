# chat-releases

Instaladores do app de chat interno da BRK. O app instalado consulta esta página para saber se há versão nova.

- **Windows:** o app baixa, confere e instala a versão nova sozinho; aparece o botão verde de atualização no topo.
- **Linux:** o app avisa que há versão nova; baixe o `.tar.gz` do release mais recente e rode `./install.sh`.

Cada instalador vem com:
- `.sha256`: o checksum do arquivo;
- `.sig`: a assinatura digital da BRK. O app só instala o que tiver uma assinatura válida.

O código-fonte não fica aqui. Licença e avisos de terceiros vão dentro de cada pacote.
