# Changelog

Este projeto passa a seguir [Versionamento Semântico](https://semver.org/lang/pt-BR/)
a partir da v2.0.0 — a primeira versão pública, liberada para a comunidade
via HACS.

O histórico de desenvolvimento anterior a esta versão (v1.6.0–v1.8.3) foi
consolidado na entrada v2.0.0; a partir daqui, toda mudança relevante é
registrada aqui antes de cada release.

## [2.2.1]

### Corrigido — serviço `intelbras_isecnet.send_raw_command`

- **`command` agora aceita mais de um byte.** Antes, qualquer valor com
  mais de um byte era recusado ("'command' deve ser um único byte"), o que
  impedia usar subcomandos. O primeiro byte é o comando e os demais são o
  subcomando, enviados antes de `content`: por exemplo `command: "4C 31"`
  (liga a PGM 1) equivale a `command: "4C"` + `content: "31"`.
- **`calculate_checksum` agora é uma única caixa de seleção.** A interface
  mostrava uma caixa (incluir o campo) e, além dela, um interruptor (o
  valor): a caixa gravava `calculate_checksum: false` e só o interruptor
  gravava `true`. Agora, marcar a caixa já grava `calculate_checksum: true`
  e não há mais o interruptor; desmarcada, o campo não é enviado e o frame
  segue exatamente como digitado. No YAML, `calculate_checksum: true` /
  `false` continuam funcionando como antes.

## [2.2.0]

### ⚠️ Quebra de compatibilidade — novo domínio `intelbras_isecnet`

O domínio da integração mudou de `intelbras_alarm` para
**`intelbras_isecnet`**, a pedido da revisão do HACS: `intelbras_alarm` já
é usado por outra integração do catálogo (`tarikbc/ha-intelbras-alarm`), e
as duas instalariam na mesma pasta `custom_components/intelbras_alarm`,
sobrescrevendo uma à outra. A pasta agora é
`custom_components/intelbras_isecnet`.

O Home Assistant liga configuração, entidades e histórico ao domínio, e
não migra isso entre domínios. Para quem atualiza da 2.1.x:

1. **Anote** as opções da central (IP, porta, senha, opções) e, se usar
   Receptor IP ou senha de leitura de EEPROM, essas também.
2. **Remova** a integração antiga: Ajustes → Dispositivos e Serviços →
   Intelbras Alarm → ⋮ → Excluir.
3. **Atualize** pelo Marketplace (antigo HACS) e **reinicie** o Home Assistant.
4. **Adicione** a integração de novo (Adicionar Integração → Intelbras
   Alarm) com os mesmos dados.
5. **Ajuste automações, scripts e dashboards**:
   - serviços: `intelbras_alarm.bypass_zone`, `intelbras_alarm.read_events`
     e `intelbras_alarm.send_raw_command` passam a ser
     `intelbras_isecnet.*`;
   - as entidades são recriadas; confira os `entity_id` (o histórico das
     antigas não é transferido).
6. Depois de concluir a migração, **confira se a pasta antiga**
   `custom_components/intelbras_alarm` ainda existe e, se existir, apague-a
   e reinicie. Ela não é mais usada e, se ficar no lugar, pode manter a
   configuração antiga carregada ao lado da nova.

Também: logs em nível debug agora usam `custom_components.intelbras_isecnet`,
e o estado salvo do switch de conexão passa a usar
`.storage/intelbras_isecnet_<entry_id>_connection_enabled`.

### Documentação

- Instruções de instalação atualizadas para o **Marketplace** do Home
  Assistant 2026.11 (HACS embutido), mantendo o passo a passo do HACS para
  a 2026.10 e anteriores.

## [2.1.6]

Ajustes pedidos na revisão do HACS (validados na pré-versão 2.1.6-beta).

### Segurança — a senha deixou de vazar nos frames exibidos e registrados

Todo frame ISECMobile carrega a senha em ASCII, e a integração a
publicava em claro: no atributo `ultimo_comando_enviado` do sensor
**"Último comando"** (que também vai para o histórico/banco do Home
Assistant), no campo `frame_enviado` da resposta do `send_raw_command` e
nos logs de nível DEBUG. Isso tornava inócuas as opções "exigir código
para armar/desarmar".

- Nova `protocol.mask_frame()`: troca os bytes da senha por `**`
  (ex.: `09 E9 21 ** ** ** ** 41 42 21 18`). Cobre os três formatos que
  carregam senha — ISECMobile, autenticação do protocolo legado E7
  (senha de leitura) e autenticação da AMT 8000.
- Usada no atributo do sensor, na resposta do `send_raw_command` e nos
  logs DEBUG de envio dos dois clientes. O frame real, com a senha,
  existe só em memória durante o envio.
- Screenshot do README (`ultimo-comando-detalhe.png`) substituído por uma
  versão com a senha mascarada.

> Quem usou a versão anterior com o histórico habilitado pode ter a
> senha gravada em estados antigos do sensor; recomenda-se trocar a senha
> na central e limpar esse histórico.

### Alterado — `send_raw_command` agora é serviço restrito a administradores

Deixou de ser um serviço de entidade (qualquer usuário podia enviar
frames arbitrários à central) e passou a ser registrado com
`async_register_admin_service` — só administradores o chamam. Em vez de
`target.entity_id`, recebe o campo opcional `config_entry_id` (pode ser
omitido quando há uma única central). **Quebra de compatibilidade**:
automações/scripts que usavam `target: entity_id:` precisam remover o
`target` (e informar `config_entry_id` se houver mais de uma central).
Agora também documentado no `README.md`.

### Corrigido

- **AMT 8000 — leitura de eventos:** `RECEPTOR_IP_EVENT_TABLE` não estava
  importada em `coordinator.py`, o que gerava `NameError` ao traduzir os
  eventos da AMT 8000.
- **Tela "Configurar" (opções) com a entrada não carregada:** o acesso a
  `hass.data[DOMAIN][entry_id]` fora do `try` derrubava o fluxo com erro
  500 quando a integração havia falhado ao iniciar (ex.: senha alterada
  na central). Agora, sem conexão persistente para reaproveitar, a nova
  senha é validada com uma conexão temporária.
- **AMT 8000 — senha incorreta na configuração inicial:** o `NackError`
  levantado na autenticação não era tratado em `async_step_user`, e o
  usuário via "erro desconhecido". Agora mostra "senha inválida".

## [2.1.5]

### Corrigido — suporte ao modo Stay (armed_home) na AMT 4010 SMART, condicionado a firmware

O comando de ativação em modo Stay (0x50) e o relato de Away/Stay no
próprio STATUS são duas capacidades **independentes** na AMT 4010
SMART, cada uma liberada a partir de um firmware diferente — antes,
a família inteira era tratada como "suporta Stay" de forma binária,
sem considerar firmware:

- **Comando Stay**: a partir do firmware **5.0**. Abaixo disso, o
  comando existe no protocolo mas a central não implementa esse modo.
- **STATUS relatando Away/Stay** (Status28/29, bits 4/5 de cada
  partição): só a partir do firmware **5.70**. Entre 5.0 e 5.69, o
  comando funciona mas o STATUS não informa o modo — a integração
  continua dependendo do rastreamento local do último comando enviado.

`alarm_control_panel.supported_features` deixou de ser fixado uma vez
no `__init__` (`self._attr_supported_features`) e passou a ser uma
`@property` reavaliada a cada consulta — corrige um bug real: antes,
se a entidade fosse criada antes do primeiro STATUS válido chegar, a
decisão sobre oferecer ou não o modo Home ficava congelada,
possivelmente errada, pelo resto da sessão.

Nos modelos/firmwares com telemetria real de Stay (AMT 4010 ≥ 5.70,
AMT 2018 E SMART), a própria central passa a ser a fonte autoritativa
— corrige a entidade agregada da central podendo ficar `armed_home`
enquanto as partições individuais continuavam `armed_away` (e
vice-versa), e ativações feitas pelo teclado físico ou outro app agora
também entram corretamente nas contagens Home/Away, não só as feitas
pelo Home Assistant. Um desarme confirmado pelo STATUS sempre invalida
a memória de Stay daquela partição, mesmo em modelos sem telemetria —
evita que um modo antigo sobreviva a um desarme externo e contamine a
próxima ativação.

Generaliza o mecanismo antes específico da AMT 2018 E SMART
(`esmart_extra.stay_a_reported`/`stay_b_reported`) para um campo comum
em `PanelStatus` (`partitions_stay_reported`, com
`partition_stay_bit_map` para diagnóstico de qual byte/bit originou
cada valor), reutilizável por qualquer modelo/firmware com telemetria
real — usado agora tanto pela 2018 E SMART quanto pela 4010 ≥ 5.70.

Validado com as funções reais de sincronização (`_sync_reported_stay_
mode`, `_remember_local_stay_command`) extraídas via AST, em 4
cenários: modelo sem telemetria preservando a memória local até um
desarme invalidá-la; modelo com telemetria sendo sobrescrito pelo
valor autoritativo da central (com a entidade agregada priorizando
Stay corretamente); comando global propagado para todas as partições
só quando não há telemetria disponível; e confirmação de que essa
propagação **não** acontece quando há telemetria (deixando o próximo
STATUS decidir). Limiares de firmware (5.0 e 5.70) testados nos dois
lados de cada fronteira, incluindo o caso limite 5.6 vs. 5.7.

### Corrigido — ordem de leitura do sensor "Último evento (Receptor IP)"

Quando o evento pertence a uma partição, ela agora aparece primeiro no
texto (ex.: "Partição B — Desativado por — HA"), evitando o formato
invertido de antes ("Desativado por — Partição B — HA").

### Corrigido — função morta removida definitivamente

`send_without_response_in_transaction()` (`panel_client.py`) — código
não usado em lugar nenhum do pacote, sobra de uma iteração anterior de
uma versão testada pela comunidade. Já tinha sido identificada como
dead code em análises anteriores desta série, mas acabou restaurada
por engano nas versões 2.1.2/2.1.3 ao corrigir uma divergência
diferente. Usuário não conseguiu dar acesso de escrita a um
colaborador via token fine-grained do GitHub (limitação atual e
documentada do próprio GitHub: esse tipo de token não suporta acesso a
repositórios onde a conta é apenas colaboradora, só onde é dona —
alternativa é o token clássico) e trouxe a correção final por conta
própria, num novo arquivo. Removida definitivamente, sem deixar
nenhuma referência.

## [2.1.3]

### Corrigido — ainda havia uma diferença em relação ao arquivo recebido do usuário

A 2.1.2 corrigiu uma remoção não autorizada (`send_without_response_
in_transaction()`), mas manteve deliberadamente uma outra diferença: a
pausa de acomodação de 1 segundo após encerrar uma sessão `0xE7`,
reaplicada dentro do lock por ter sido combinada explicitamente com o
usuário numa rodada anterior. Usuário esclareceu que não deveria haver
diferença nenhuma, nem essa.

Corrigido removendo essa pausa também — `coordinator.py` volta a ser
idêntico, byte a byte, ao arquivo recebido do usuário (junto com os
outros 7 arquivos, já idênticos desde a 2.1.2). Nenhuma linha de
código diverge mais do que foi testado e enviado pelo usuário.

`README_DETALHADO.md` atualizado de volta: a seção sobre o
encerramento de sessão `0xE7` não menciona mais a pausa de 1s, já que
ela não existe mais nesta versão.

## [2.1.2]

### Corrigido — divergência entre o que foi pedido e o que foi publicado na 2.1.1

Na 2.1.1, além da mudança combinada explicitamente com o usuário
(manter a pausa de acomodação de 1s dentro do lock — ver `2.1.1`
abaixo), também foi removida por conta própria a função
`send_without_response_in_transaction()` de `panel_client.py` (código
não usado em lugar nenhum, sugerido como remoção numa análise anterior)
— sem reconfirmar isso com o usuário depois que o pedido explícito
final foi "implemente na íntegra". Usuário percebeu a divergência e
pediu correção.

Corrigido restaurando a função exatamente como estava no arquivo
recebido do usuário. Confirmado com diff byte a byte contra o arquivo
original: 7 dos 8 arquivos adotados na 2.1.1 já eram idênticos; agora
o oitavo (`panel_client.py`) também é — a única diferença
remanescente, em `coordinator.py`, é exatamente a pausa de 1s mantida
dentro do lock, que foi um pedido explícito do usuário, não uma
liberdade tomada.

## [2.1.1]

Passou por duas rodadas de pré-lançamento (v2.1.0-beta e v2.1.1-beta,
com várias correções cada) antes de se tornar oficial — resumo
consolidado abaixo. Detalhe completo de cada mudança, incluindo
commits, análises comparativas com versões alternativas testadas por
usuários, e testes isolados, disponível no histórico do git.

### Corrigido — arquitetura de comunicação (causa raiz de instabilidades reais)

- **Causa raiz dos timeouts de status, identificada e corrigida em
  camadas**: investigação com log real em produção revelou que o
  `update_interval` sub-segundo do `DataUpdateCoordinator` do próprio
  Home Assistant não é preciso o suficiente (confirmado direto no
  código-fonte do HA — o scheduler não foi desenhado para isso, e
  produzia rajadas de 6-8 consultas em menos de 100ms seguidas de
  pausas, não a cadência estável pretendida). Substituído por um
  **scheduler próprio** (`update_interval=None`), que nunca tenta
  "recuperar" atraso e agenda o polling com precisão de verdade.
  Autenticação e consulta em protocolos com sessão (`0xE7`) passaram a
  rodar como **transação atômica**, evitando que o polling rápido se
  intercalasse no meio de uma troca autenticada. Depois disso, uma
  segunda causa foi encontrada e corrigida: bytes residuais de uma
  sessão `0xE7` anterior (a resposta de logout que nunca líamos)
  dessincronizavam o leitor genérico da consulta de status seguinte —
  corrigido enviando o logout de verdade, lendo e validando sua
  resposta completa, e fechando a conexão TCP incondicionalmente ao
  final de toda sessão `0xE7`, sucesso ou falha. Todas essas correções
  foram validadas com testes reais (sockets de verdade, locks
  concorrentes, reprodução exata dos padrões de bytes observados em
  produção), não apenas inspeção de código.
- **Prioridade de comando sobre o scheduler de status**: comandos do
  usuário (armar, desarmar, PGM, etc.) agora têm prioridade sobre a
  próxima consulta periódica — esperam apenas a consulta que já
  estiver em andamento no momento em que chegam, nunca ficam atrás de
  uma nova consulta que o scheduler dispararia por coincidência de
  tempo.
- **Inicialização do Home Assistant demorando exageradamente** após
  atualizar: o scheduler próprio criava sua tarefa de fundo com
  `hass.async_create_task()`, que fica registrada num conjunto que
  `hass.async_block_till_done()` espera terminar — e como o scheduler
  roda indefinidamente, isso travava a inicialização. Corrigido usando
  `entry.async_create_background_task()`, documentado pelo próprio HA
  como seguro para esse propósito.
- **Entidades não ficavam indisponíveis** quando o switch "Conexão com
  a central" era desligado (ou a integração subia com ele já
  desligado): o mecanismo que marca isso agora é explícito e
  imediato, sem depender de uma tentativa de comunicação falhar
  primeiro.
- **Botões de ação (pânico, anular zonas, sincronizar nomes) nunca
  refletiam mudança de disponibilidade**, em nenhuma direção — nem
  ficavam indisponíveis ao desligar a conexão, nem voltavam a ficar
  disponíveis ao religar. Bug pré-existente, só ficou visível quando a
  correção anterior passou a marcar a indisponibilidade corretamente.
- **Consulta de tensão continuava rodando após remover a senha do app
  remoto** na reconfiguração da integração — corrigido lendo a senha
  sempre em tempo real da configuração.
- **Sensor "Últimos eventos"** não ficava indisponível quando a
  comunicação com a central falhava (checava só se a funcionalidade
  estava habilitada, não se a conexão estava saudável).
- Tolerância a falhas isoladas de status refinada: a primeira falha
  consecutiva fica em nível de depuração (silenciosa); só a partir da
  segunda seguida é que gera aviso no log — evita ruído por um soluço
  isolado sem esconder uma interrupção real. Mensagens de falha agora
  incluem contexto de diagnóstico (idade da última sessão `0xE7`, se o
  logout foi confirmado, se há suspeita de reinicialização de rede em
  andamento).

### Adicionado

- **Suporte experimental à AMT 8000** (protocolo próprio, autenticação
  e status funcionando; câmera de eventos ainda sem decodificar a
  imagem em si) — nada testado contra hardware real ainda.
- **Nomes de usuário nas mensagens do Receptor IP** e tabela de
  eventos ampliada de 68 para 132 códigos.
- **Nomes de zona/usuário agora sobrevivem a reinícios** do Home
  Assistant (antes eram perdidos e precisavam ressincronizar).
- **Nova opção "Consultar tensão da fonte/bateria"**, independente da
  senha do app remoto: em modelos com firmware antigo, a senha é
  obrigatória só para nomes de zona/eventos — antes, removê-la para
  desligar a tensão quebrava essa outra funcionalidade também. Marcada
  por padrão (sem quebrar quem já usa a funcionalidade hoje).
- **Detecção experimental de reinicialização de rede da central**: um
  sensor de diagnóstico novo correlaciona o fechamento gracioso (FIN)
  da conexão de comandos/status com o do Receptor IP dentro de uma
  janela de 1 segundo — indício de que a própria central reiniciou seu
  subsistema de rede, não um problema da integração. Puramente
  diagnóstico, não muda disponibilidade de nenhuma entidade funcional.
- Receptor IP reconhece o comando de solicitação de data/hora da
  central (não responde com calendário ainda — a central já mantém
  sincronismo por outro canal).

### Desempenho

- `always_update=False` no `DataUpdateCoordinator` e um filtro na
  resposta bruta antes de interpretar — evita reescritas de estado e
  notificações desnecessárias quando os dados não mudam.
- Corrigida a granularidade de segundo na AMT 8000, causa real de até
  60 atualizações/minuto desnecessárias.
- Timeout de leitura da consulta de status reduzido de 3s para 300ms
  (família 1016/2018/4010 e derivadas — não afeta a AMT 8000): falha
  rápido numa troca travada, deixando o scheduler tentar de novo
  quase na hora, em vez de bloquear o ciclo por até 3 segundos.

## [2.0.3]

### Corrigido
- **Integração travava (entidades indisponíveis) ao recarregar ou ao
  reconfigurar** (ex.: adicionar a senha de leitura de mensagens) — só
  recuperava com um reinício completo do Home Assistant. Causa: o
  fechamento da conexão TCP com a central (`writer.wait_closed()`, e o
  equivalente no servidor Receptor IP) não tinha nenhum timeout de
  proteção — se a central (dispositivo embarcado, pilha TCP simples)
  não confirmasse o fechamento de forma limpa, a chamada podia travar
  **indefinidamente**, impedindo o descarregamento da integração de
  terminar. Corrigido com um timeout de 3s: se o fechamento não for
  confirmado a tempo, a integração desiste de esperar e segue em
  frente mesmo assim. **Confirmado pelo usuário**, reproduzindo os
  dois cenários relatados antes da correção e validando que não
  travam mais depois dela.

### Documentação
- README.md/README_DETALHADO.md: tabela de modelos/firmwares testados
  reorganizada — a observação sobre o firmware 6.2 (AMT 4010 SMART)
  virou nota de rodapé numerada, em vez de texto longo dentro da
  célula da tabela.

## [2.0.2]

Passou por 6 rodadas de pré-lançamento (v2.0.2-beta.1 a beta.6) antes de
se tornar oficial — resumo consolidado abaixo. Detalhe completo de cada
mudança, incluindo commits e testes isolados, disponível no histórico
do git.

### Corrigido — bugs reais de estabilidade
- **CPU alta com o switch "Conexão com a central" desligado**: o
  agendador do próprio Home Assistant continuava se reagendando
  sozinho, mesmo com cada tentativa falhando instantaneamente — chegou
  a milhares de chamadas por segundo em log real. Corrigido
  interrompendo o agendamento por completo enquanto o switch estiver
  desligado, tanto ao desligar manualmente quanto se a integração já
  subir desligada.
- **Resposta de status truncada tratada como sucesso**: um bug de
  firmware conhecido (AMT 4010 SMART, firmware 6.2) fazia a central
  enviar uma resposta menor que o esperado de vez em quando — agora
  tratado como falha isolada e tolerada (mantém o último dado bom
  conhecido), não como um status válido incompleto.
- **Leitura legada de EEPROM (nomes de zona/eventos) tinha 3 bugs
  reais**, todos corrigidos: conexão isolada que sempre falhava (a
  central só aceita um cliente por vez — corrigido reaproveitando a
  conexão persistente já existente), botão de sincronizar não
  aparecia pro caminho novo, e a mesma lacuna em mais dois pontos
  (sincronização automática na configuração inicial e a entidade
  "Últimos eventos").

### Adicionado — compatibilidade de modelos, bem mais ampla
- **8 novos modelos reconhecidos automaticamente**: AMT 2008 RF, AMT
  2010, AMT 2018 (base), AMT 2110, AMT 2118 EG, AMT 3010, AMT 2018 E3G,
  GPRS 1000 UN — confirmado por engenharia reversa do app oficial que
  todos eles são tratados de forma idêntica à AMT 2018 E/EG já
  suportada (mesma classe do app, mesmo comando, mesmos offsets).
- **ANM 24 Net**: nome corrigido ("ANM 24 Net", não "AMN 24 NET" como
  antes) e adicionada a variante G2.
- **AMT 2018 E Smart**: comando de status próprio (`0x5D`, não `0x5A`)
  identificado e implementado corretamente, com validação posição por
  posição contra o app oficial. Ganhou também dados adicionais
  exclusivos desse modelo: diagnóstico de rede/celular (2 sensores
  novos), atributos extras nas zonas 25-48 (sem fio, tamper, curto,
  bateria, supervisão RF), e o status de Stay por partição reportado
  diretamente pela própria central.
- Nenhum dos modelos novos (os 8 + AMT 2018 E Smart) foi testado
  contra hardware real ainda — toda essa expansão vem de engenharia
  reversa do app oficial, documentada com o nível de confiança de
  cada item no README_DETALHADO.md.

### Adicionado — nomes de zona e eventos, cobertura bem maior
- **Novo caminho para modelos/firmwares fora do limiar do `0x5C`**
  (ex.: AMT 1016 NET com firmware antigo, que antes ficava sem essa
  função por completo): protocolo legado (`0xE7` + senha de leitura de
  mensagens opcional), confirmado funcionando de ponta a ponta em
  hardware real — nomes de zona, usuário e log de eventos completo.
- **12 novos códigos de evento confirmados** na tabela de tradução
  (de 22 para 26), a partir de leituras reais de log de eventos.

## [2.0.1]

### Corrigido
- `hacs.json`: removida a chave `domains`, não reconhecida pelo schema de
  validação do HACS (`extra keys not allowed @ data['domains']`) — o
  domínio já é detectado automaticamente a partir do `manifest.json`
  dentro de `custom_components/`, não precisa (nem pode) ser declarado
  aqui. Corrige a falha na validação `hacsjson` do workflow
  `hacs/action`.

## [2.0.0] — Primeira versão pública

Primeira versão liberada para a comunidade. Consolida meses de
desenvolvimento e testes em hardware real (AMT 1016 NET, AMT 2018 E/EG,
AMT 4010 SMART) em uma base considerada estável para uso público.

### Adicionado
- Suporte a AMT 1016 NET, AMT 2018 E/EG, AMT 2018 E SMART, AMN 24 NET e
  AMT 4010 SMART via protocolo ISECNet/ISECMobile
- Entidades de alarme (central + partições), zonas, PGMs, sirene,
  sensores de bateria/diagnóstico
- Serviços `bypass_zone`, `send_raw_command` (diagnóstico avançado) e
  `read_events` (leitura do log de eventos via EEPROM)
- Sincronização de nomes de zona e leitura de eventos via EEPROM
  (`0x5C`), restrita aos modelos/firmwares com esse comando liberado
- **Receptor IP**: recepção de eventos em tempo real empurrados pela
  própria central (opcional, desligado por padrão)
- Templates de issue no GitHub para relatar problemas e sugerir
  funcionalidades

### Documentado
- README com passo a passo de instalação/configuração
- README_DETALHADO com toda a engenharia reversa do protocolo,
  decisões técnicas e limitações conhecidas
- Disclaimer de responsabilidade (projeto sem vínculo com a Intelbras)

### Corrigido nesta versão
- Lista de modelos testados: firmware da AMT 2018 E/EG corrigido de 6.2
  para 4.7 (valor realmente validado)
- Tabela de eventos do Receptor IP: adicionados os códigos `1361`
  ("Falha keep alive ethernet") e `3361` ("Keep alive ethernet
  recuperado")
- Documentação do Receptor IP: adicionado aviso sobre o sentido da
  conexão (central → Home Assistant) para redes com VLAN/segmentação
