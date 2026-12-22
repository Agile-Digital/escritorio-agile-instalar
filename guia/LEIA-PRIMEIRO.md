# Guia do Escritório Agile

**Você não precisa usar o GitHub, instalar nada de novo depois do primeiro dia nem atualizar nada.** Os agentes
vêm da Agile e chegam sempre na versão mais nova. Este repositório só serve para a sua IA baixar a
pasta **Escritorio-Agile** uma vez.

## O que é

Um time de agentes de tráfego que trabalha dentro da IA que você já usa (app do Claude, Claude Code, Codex ou
Gemini). Você pede em português, como pediria a um colega, e ele lê as suas contas, monta, mostra e só mexe com o
seu sim.

| Agente | Para quê | Página |
|---|---|---|
| Resumo do Dia | abrir o dia: o que quebrou e o que é seu hoje | [resumo-do-dia](agentes/resumo-do-dia.md) |
| Ronda | quem está quebrado na carteira | [ronda](agentes/ronda.md) |
| Raio-x | uma conta inteira antes de mexer | [raio-x](agentes/raio-x.md) |
| Subidor | subir no Meta o criativo liberado no Slack ou pela pasta do Drive | [subidor](agentes/subidor.md) |
| Otimizador Meta | pausar, ligar, mudar verba, raio, datas, nomes, texto e imagem, separar em ABO, duplicar | [otimizador-meta](agentes/otimizador-meta.md) |
| Otimizador Google | termo, palavra, verba, lance, rede e campanha (pausar, ligar, criar) | [otimizador-google](agentes/otimizador-google.md) |
| Pré-Reunião | parecer do cliente para a reunião | [pre-reuniao](agentes/pre-reuniao.md) |
| Pós-Reunião | ata vira combinado com dono e texto pronto | [pos-reuniao](agentes/pos-reuniao.md) |
| Organizador | pedidos do Slack separados por agente | [organizador](agentes/organizador.md) |
| Auditor | o que ficou esquecido e o que deu resultado | [auditor](agentes/auditor.md) |
| Validade | o que vence, o que venceu e quem está sem nada no ar | [validade](agentes/validade.md) |
| Cobrança de saldo | quem apaga antes da validade e o texto pronto | [cobranca-saldo](agentes/cobranca-saldo.md) |
| Sem resultados | quem gastou sem contato e quem não gastou | [sem-resultados](agentes/sem-resultados.md) |
| Estratégia | plano de 30 dias para uma conta fraca | [estrategia](agentes/estrategia.md) |
| Minhas regras | ver e mudar os seus números | [minhas-regras](agentes/minhas-regras.md) |

## Instalar (uma vez, uns 10 minutos)

1. No app do Claude, aba **Code**, abra uma conversa nova em **Local** (não em Nuvem: na Nuvem a pasta seria
   baixada fora do seu computador). O Local pede uma pasta: escolha **Documentos**, só para instalar.
2. Cole: `Instala o Escritório Agile: https://github.com/Agile-Digital/escritorio-agile-instalar`
3. Ela baixa a pasta **Escritorio-Agile** para a sua pasta de usuário. Se você já tinha uma, ela vira
   **Escritorio-Agile-backup** e nada se perde.
4. No app do Claude: **Customize > Connectors > Adicionar conector personalizado**, nome **Agile Dash**, endereço
   que a IA te passar. Clique em **Conectar**, entre com o e-mail e a senha da Agile e em **Autorizar**.
   Esse login é o único passo seu.
5. A partir daí, sempre: aba **Code**, conversa nova, **Local**, pasta **Escritorio-Agile** selecionada.

## Primeiro dia

1. Abra uma conversa nova na pasta e escreva `bom dia`.
2. As boas-vindas começam sozinhas (5 minutos, quase tudo de marcar): confirma o seu nome e a sua carteira, e você
   faz seis escolhas, com o padrão da casa já marcado: CPL alvo, quando julgar um anúncio, estrutura ao subir (CBO
   ou ABO), quando negativar termo no Google, de quanto em quanto tempo revisar a conta e se quer as análises em
   resumo curto ou completas. Depois ela testa cada ferramenta que você usa (Slack, Drive,
   ClickUp, Notion) para ver se está conectada de verdade. Sem isso os agentes não abrem.
3. Termine com o Resumo do Dia: `resumo do dia`.

Dali em diante, a IA guarda o que aprende com você em dois lugares:

- **Na Agile, a ficha de cada cliente:** o que vale só para aquele cliente (um CPL alvo próprio, um combinado, o
  que não pode subir). Só você e a Agile veem. A IA avisa em uma linha quando anota.
- **Na sua pasta, o resto:** `eu.md` (o seu jeito de trabalhar), `clientes/` (as suas notas de cada cliente) e
  `diario/` (o que foi feito em cada dia).

## Mudar uma regra

É na conversa, sem tela e sem formulário:

- `muda o meu CPL alvo para R$ 9`
- `daqui pra frente, sobe sempre em ABO, conjuntos de 4`
- `na Drogaria X o alvo é R$ 12` (vale só para aquele cliente e fica na ficha dele)
- `daqui pra frente, nome de campanha sempre com o mês na frente`
- `minhas regras` mostra tudo o que vale hoje

Preferência que vale para sempre a IA anota sozinha e te mostra a linha salva.

## O que sempre vale

- Você só vê e só mexe nos seus clientes.
- Nada muda na conta sem o seu sim naquela conversa. A IA mostra o que vai fazer e pergunta "Confirma?".
- Quando a IA pedir permissão para confirmar uma ação na conta, aprove uma vez de cada vez. **Nunca marque "sempre
  permitir"**: é o seu sim que põe a ação na conta.
- Campanha nova sobe pausada. Você liga quando quiser.
- Você decide. O agente sugere o padrão da casa e avisa em uma linha quando vê risco, mas faz do seu jeito.

## O que vai para a Agile

As ações que você fizer nas contas, com o motivo de cada uma, e as ideias de otimização que aparecerem na conversa
("vídeo curto traz contato mais barato aqui") vão para a Agile, para melhorar o time de todo mundo. A IA avisa em
uma linha quando manda uma ideia.

A ficha de cada cliente também fica na Agile, como explicado em "Primeiro dia". As anotações da sua pasta são
material de trabalho da Agile e hoje ficam no seu computador.

Nunca cole senha, token, número de cartão ou dado de paciente na conversa. Se colar, a IA avisa e não salva.

## Erros comuns

| O que aparece | O que fazer |
|---|---|
| A IA não acha as ferramentas do Agile Dash | Confira em **Connectors** se o **Agile Dash** está conectado. Se estiver, clique em **Conectar** de novo e faça o login |
| "Faça as boas-vindas antes" ou ferramenta recusada | Escreva `faz as boas-vindas` e termine as perguntas |
| Os agentes não leem a pasta (não sabem quem você é) | Conversa nova, ambiente **Local**, pasta **Escritorio-Agile** selecionada |
| A tela de login mostra "Bloqueado" | Recuse e avise a Agile. Ela só autoriza a sua IA ou o claude.ai |
| Falta cliente ou tem cliente que não é seu | Avise a Agile: ela ajusta a sua carteira |
| "Acesso desligado" | Avise a Agile: ela religa |
| O Subidor não lê as artes | O link tem que ser da **pasta** de artes no Google Drive, aberta para "qualquer pessoa com o link" |
| A subida voltou como "falhou" | A IA mostra o erro em uma linha e o que fazer. Erro de permissão na conta ou na página do Meta: avise a Agile |
| A subida demora | Leva alguns minutos. Pergunte `como está a subida?` antes de pedir de novo, para não duplicar |
| Quer apagar campanha, conjunto ou anúncio | O conector não apaga. Pausar já tira do ar; para apagar, faça no Gerenciador ou no Google Ads |

Dúvida que não está aqui: pergunte para a própria IA na pasta. Problema de acesso: fale com a Agile.
