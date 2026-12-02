# Relatório técnico: RedesChat

**Disciplina:** Redes de Computadores II  
**Autores:** Lucas Pedoras Larangeira e Juan Prado da Silva

## 1. Objetivo

O projeto implementa um sistema de chat cliente-servidor para comunicação em tempo real entre múltiplos usuários. Um servidor central autentica as conexões, mantém o estado das sessões e encaminha mensagens, eventos de presença e arquivos.

A mesma aplicação gráfica pode ser iniciada como servidor ou cliente. O endereço e a porta são configuráveis para permitir execução em máquinas distintas da mesma rede local.

## 2. Tecnologias

| Componente | Escolha |
|---|---|
| Linguagem | C++20 |
| Interface | Qt 6 Widgets |
| Rede | Qt Network (`QTcpServer` e `QTcpSocket`) |
| Transporte | TCP sobre IPv4 |
| Serialização | JSON UTF-8 |
| Persistência | SQLite pelo Qt SQL |
| Compilação | Xmake |
| Plataforma-alvo | Linux x86_64 |

## 3. Arquitetura

O sistema segue uma arquitetura cliente-servidor centralizada. Clientes não estabelecem conexões diretas entre si. Toda operação passa pelo servidor, inclusive mensagens privadas e arquivos.

```text
Cliente A                         Servidor central                         Cliente B
MainWindow                           ChatServer                            MainWindow
    |                                   |                                     |
ChatClient <== TCP: [tamanho][JSON] ==> sessões por socket <== TCP =========> ChatClient
    |                                   |                                     |
    +-- mensagem para B --------------> | -- valida e encaminha ------------>+
                                        |
                                        +-- Qt SQL --> SQLite
```

Cada cliente mantém uma conexão TCP persistente com o servidor. O fluxo normal é: conexão, `hello`/`hello_ack`, cadastro ou login, comandos autenticados, respostas e eventos assíncronos e, por fim, desconexão com limpeza da sessão. Somente o servidor acessa o banco; clientes nunca se comunicam diretamente.

### 3.1 Componentes

```text
MainWindow
  interface, navegação, salas, mensagens e arquivos

ChatClient
  conexão TCP, framing, comandos e eventos recebidos

ChatServer
  sessões, autenticação, presença, roteamento e transferências

MessageProtocol
  prefixo de tamanho, JSON e buffer incremental

Database
  contas, salas e histórico em SQLite
```

### 3.2 Concorrência

O projeto utiliza processamento assíncrono orientado a eventos, sem criar uma thread por cliente. `QTcpServer` e `QTcpSocket` integram-se ao event loop do Qt e notificam a aplicação por eventos como:

- `newConnection`: nova conexão pendente.
- `readyRead`: bytes disponíveis sem bloquear a interface.
- `disconnected`: encerramento normal ou queda da conexão.
- `errorOccurred`: erro de socket.

Cada socket possui uma `ClientSession` própria, contendo buffer de recepção, estado do handshake, usuário autenticado e salas participantes. Esse modelo permite múltiplos clientes simultâneos sem bloquear a GUI.

## 4. Justificativa da escolha do TCP

TCP foi escolhido porque o chat precisa preservar mensagens, ordem e integridade dos arquivos.

### 4.1 Confiabilidade

TCP usa números de sequência, confirmações e retransmissões para recuperar segmentos perdidos enquanto a conexão estiver válida. Em UDP, seria necessário implementar confirmações, temporizadores, retransmissão, deduplicação e remontagem na aplicação.

Essa confiabilidade termina quando a conexão cai. A aplicação detecta a desconexão e limpa a sessão, mas não retransmite mensagens nem retoma arquivos automaticamente após uma reconexão.

### 4.2 Ordenação

TCP entrega os bytes na ordem correta. Isso é importante para conversas e indispensável para os blocos de arquivo. A aplicação ainda valida offsets e SHA-256, mas não precisa reordenar datagramas.

### 4.3 Controle de fluxo

A janela de recepção do TCP limita os bytes em trânsito quando o receptor está temporariamente mais lento. Ainda pode haver dados aguardando no buffer local do socket, risco limitado neste projeto pelo tamanho máximo de arquivo de 10 MiB.

### 4.4 Controle de congestionamento

TCP adapta a taxa de transmissão às condições da rede. Isso reduz o risco de agravar congestionamento durante transferências de arquivo ou uso simultâneo por vários clientes.

### 4.5 Desempenho e experiência

UDP possui menor overhead e pode ser preferível para voz ou vídeo em tempo real, nos quais uma perda ocasional é aceitável. No chat, uma pequena latência adicional é menos prejudicial do que perder, duplicar ou inverter mensagens. Para mensagens e arquivos limitados a 10 MiB, considerou-se aceitável o overhead do TCP e do Base64; não foi realizado benchmark comparativo com UDP.

Como chat e arquivo compartilham a mesma conexão, uma sequência de blocos pode atrasar mensagens posteriores. O limite de tamanho e os blocos de 32 KiB reduzem esse impacto; uma evolução possível seria usar uma fila com prioridade ou conexão separada para arquivos.

### 4.6 Limite de mensagens

TCP é um fluxo de bytes e não preserva chamadas de `write()`. O protocolo próprio resolve isso com 4 bytes big-endian contendo o tamanho do JSON. O receptor acumula dados até formar um frame completo e também processa vários frames concatenados.

## 5. Protocolo de aplicação

O formato geral é:

```text
[uint32 tamanho em big-endian][JSON UTF-8 compacto]
```

O payload máximo é 1 MiB. Depois de conectar, o cliente negocia a versão com `hello`. Cadastro e login são permitidos após o handshake; operações de chat exigem autenticação.

Categorias implementadas:

- Handshake e erros.
- Cadastro e login.
- Presença e listagem.
- Mensagens de sala e privadas.
- Criação, entrada e saída de salas.
- Histórico persistente.
- Oferta, aceite, blocos e conclusão de arquivos.

Estrutura dos principais comandos e eventos:

| `type` | Direção | Campos principais |
|---|---|---|
| `hello` / `hello_ack` | C→S / S→C | `protocolVersion` inteiro |
| `register` / `login` | C→S | `username`, `password` |
| `register_result` / `login_result` | S→C | `success`, `username`, `message` |
| `list_users` / `user_list` | C→S / S→C | `users` no resultado |
| `user_joined` / `user_left` | S→C | `username` |
| `private_message` | C→S→C | `recipient`, `text`; servidor acrescenta `sender` e `timestamp` |
| `create_room` / `join_room` / `leave_room` | C→S | `room` |
| `room_list` / `room_joined` / `room_left` | S→C | lista ou nome da sala |
| `room_message` | C→S→C | `room`, `text`; servidor acrescenta `sender` e `timestamp` |
| `room_history` | S→C | `room`, array `messages` |
| `file_offer` / `file_response` | ambas | metadados, hash, tamanho e decisão do destinatário |
| `file_chunk` / `file_complete` | C→S→C | UUID, offset e bloco Base64 |
| `file_result` / `error` | S→C | `success`, `code` ou `message` conforme o tipo |

Os comandos textuais da GUI são traduzidos para o protocolo: `/lista` gera `list_users`, `/msg usuário texto` gera `private_message` e `/sair` encerra a conexão TCP. Texto comum gera `room_message` para a sala selecionada. A especificação completa, com todos os tipos e exemplos JSON, está em [protocol.md](protocol.md).

## 6. Autenticação

O cadastro exige apelido único e senha não vazia. Os apelidos são sensíveis a maiúsculas. Uma sessão autenticada não pode trocar de identidade sem desconectar e abrir uma nova conexão.

O servidor não armazena a senha diretamente. Para cada usuário:

1. Gera um salt aleatório de 16 bytes.
2. Deriva um hash SHA-256 iterado.
3. Persiste apenas apelido, hash e salt.
4. Repete a derivação durante o login para comparar o resultado.

O mesmo usuário não pode manter duas sessões simultâneas.

## 7. Salas e mensagens

Após autenticar, todo cliente entra em `geral`. Essa sala não pode ser abandonada. Salas adicionais são persistentes e cada sessão pode participar de várias simultaneamente.

O servidor mantém um conjunto de sockets para cada sala. Ao receber uma mensagem, verifica se a sessão pertence à sala antes de encaminhar somente aos seus membros.

Mensagens privadas são entregues apenas ao destinatário e ao remetente. O campo `sender` é gerado pelo servidor a partir da sessão, impedindo que o cliente escolha outro remetente.

## 8. Persistência

SQLite foi escolhido porque não exige daemon, porta, usuário administrativo ou configuração externa. Todo o banco fica em um arquivo criado automaticamente pelo servidor.

Tabelas:

```text
users
  username, password_hash, salt

rooms
  name, created_at

room_messages
  id, room, sender, content, created_at
```

Ao entrar em uma sala, o cliente recebe as últimas 100 mensagens em ordem cronológica. Participações e usuários online permanecem em memória porque deixam de existir quando a conexão termina.

## 9. Transferência de arquivos

Arquivos são privados e passam pelo servidor. O destinatário pode aceitar ou recusar e escolhe o caminho de gravação.

- Limite: 10 MiB.
- Blocos: 32 KiB antes de Base64.
- Integridade: SHA-256.
- Controle: identificador UUID e offset por bloco.
- Autorização: o servidor só aceita blocos depois do aceite explícito do destinatário.
- Falhas: recusa, bloco inválido ou desconexão cancelam a transferência.

O servidor não salva o conteúdo; apenas mantém o estado temporário e encaminha os frames.

## 10. Tratamento de erros

Casos tratados:

- Servidor indisponível e conexão recusada.
- Timeout de conexão após cinco segundos.
- IP ou hostname incorreto.
- Porta inválida na interface.
- Frame excessivo ou JSON inválido.
- Versão incompatível do protocolo.
- Apelido duplicado ou credenciais incorretas.
- Segunda sessão do mesmo usuário.
- Sala inexistente ou envio sem participação.
- Destinatário privado offline.
- Arquivo excessivo, recusa, offset incorreto ou desconexão.
- Queda de cliente, com remoção de salas e notificações de saída.

## 11. Testes automatizados realizados

| Teste | Cobertura | Resultado atual |
|---|---|---|
| `protocol_tests` | Fragmentação, concatenação e frame excessivo | Aprovado |
| `database_tests` | Conta, senha, sala, histórico e reabertura do banco | Aprovado |
| `network_smoke` | Três clientes, autenticação, reautenticação rejeitada, presença, broadcast, privado, salas e desconexões | Aprovado |
| `file_transfer_smoke` | Recusa inicial, aceite posterior, arquivo de 90.000 bytes em vários blocos e comparação byte a byte | Aprovado |
| GUI offscreen | Inicialização da interface sem falha | Aprovado |
| Portáteis sem rede | Inicialização do AppImage, `.run` e ZIP em namespace sem rede, usando a plataforma `offscreen` | Aprovado |
| Dependências portáteis | Auditoria por `ldd` do executável, plugins e bibliotecas empacotadas | Aprovado |

Os testes foram executados em 2 de dezembro, no Ubuntu 26.04 x86_64 sob WSL2, com Qt 6.9.1. Todos terminaram com código zero. O pacote também foi verificado separadamente em um rootfs Ubuntu 22.04 limpo. Esses testes verificam a lógica, mas não substituem firewall e isolamento entre máquinas físicas.

## 12. Validação de rede e portabilidade

O teste automatizado `network_smoke` executou um servidor e três clientes simultâneos pela interface de loopback. Foram aprovados autenticação, presença, broadcast, mensagem privada e isolamento entre salas. O teste `file_transfer_smoke` validou a transferência em múltiplos blocos e a integridade byte a byte.

O mesmo `network_smoke` também foi executado usando o IPv4 da interface virtual do WSL em vez de `127.0.0.1`, confirmando que o servidor escuta em interfaces externas e que o endereço não está fixo no código. Os três clientes permanecem no mesmo ambiente, portanto o teste não reproduz firewall, VLAN ou hosts físicos.

O executável portátil também foi iniciado em um Ubuntu 22.04 base limpo, sem rede, `sudo`, Xmake ou Qt instalado. A auditoria de dependências não encontrou bibliotecas ausentes no pacote.

O teste físico está agendado para 3 de dezembro, após a entrega do relatório. Por isso, não há resultado de laboratório inventado neste documento. Firewall, VLAN e isolamento entre clientes dependem da infraestrutura institucional e serão registrados durante o ensaio presencial seguindo [teste-laboratorio.md](teste-laboratorio.md).

## 13. Dificuldades e soluções

### Fronteiras de mensagem no TCP

Inicialmente, uma mensagem JSON não poderia ser associada diretamente a um evento `readyRead`. A solução foi criar framing por tamanho e buffers independentes por socket.

### Integração do Qt com Xmake

O Xmake fornecia wrappers para Widgets e Network, mas não para Qt SQL. Foi criado um wrapper local mínimo `qt6sql` que reutiliza o mesmo SDK Qt 6.9.1 e expõe `Qt6Sql` sem introduzir outra instalação.

### Ambiente WSL

WSL é adequado para desenvolvimento com WSLg, mas WSL2 usa rede virtual/NAT. A solução foi separar a validação em três níveis: testes automatizados em loopback, repetição pelo IPv4 virtual não-loopback e execução do pacote em Ubuntu 22.04 limpo. O teste institucional permanece separado por depender da rede física.

### Compatibilidade do pacote Linux

O comando `scripts/build-portable.sh` recompila o projeto dentro de um rootfs Ubuntu 22.04 e gera AppImage, executável `.run` autoextraível e ZIP. Qt, plugins e dependências não pertencentes à glibc acompanham os artefatos. Uma auditoria rejeita símbolos posteriores a `GLIBC_2.35`, e os três formatos são iniciados em um namespace sem rede antes do teste físico.

### Eventos assíncronos em testes

Conexão, handshake, autenticação e mensagens chegam em momentos diferentes. Os testes foram escritos como pequenos cenários orientados a callbacks, com timeout para detectar estados não alcançados.

### Persistência sem serviço externo

A exigência de executar sem configuração administrativa inviabilizava depender de um servidor de banco separado. SQLite foi adotado para criar schema, índices e sala `geral` automaticamente. O teste `database_tests` confirmou reabertura e permanência de contas, salas e histórico.

### Arquivos sobre JSON

JSON não transporta bytes arbitrários diretamente. Os blocos são convertidos para Base64, aceitando aproximadamente 33% de overhead em troca de simplicidade e integração com o protocolo existente.

### Limpeza após desconexão

Uma queda pode ocorrer sem o comando `/sair`, deixando presença, salas ou transferências pendentes. A limpeza foi centralizada no evento `disconnected`: o servidor remove a sessão das salas, atualiza a lista, emite eventos de saída e cancela transferências associadas. O teste de rede encerra um cliente e depois o servidor para verificar as duas pontas.

## 14. Limitações e melhorias futuras

- O transporte não usa TLS; captura de rede pode revelar credenciais e mensagens.
- A derivação de senha é didática e deve ser substituída por Argon2id, scrypt ou PBKDF2 em produção.
- Mensagens privadas não são persistidas.
- Arquivos são carregados em memória e limitados a 10 MiB.
- O teste físico de 3 de dezembro ainda precisa observar a política de firewall e o isolamento entre clientes da rede institucional.
- A aplicação usa IPv4; suporte completo a IPv6 pode ser adicionado futuramente.

## 15. Conclusão

O projeto demonstra sockets TCP, protocolo de aplicação, processamento assíncrono, autenticação, roteamento centralizado, persistência e transferência de arquivos. A escolha de TCP simplificou confiabilidade, ordenação e controle de tráfego, enquanto Qt permitiu integrar rede e GUI no mesmo event loop.

Os testes automatizados, a conexão pelo IPv4 virtual e a validação em Ubuntu 22.04 limpo confirmam a aplicação e o pacote portátil no ambiente disponível antes da entrega. O ensaio presencial de 3 de dezembro complementará a validação com as condições específicas da rede institucional.
