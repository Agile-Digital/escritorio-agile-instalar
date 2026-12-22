# Otimizador Meta

**Para que serve:** cuidar do que já está no ar no Meta: achar o que gasta sem trazer conversa, pausar ou ligar
anúncio, conjunto e campanha, mudar verba, raio, datas, nomes, texto e
imagem do anúncio, separar em ABO e duplicar, pelos seus números.

## Peça assim

- `otimiza o Meta`
- `roda o Meta da Drogaria X`
- `pausa o anúncio da arte 4 da Farmácia Y, não trouxe nenhuma conversa`
- `pausa o conjunto da oferta de dezembro, já venceu`
- `liga de novo o conjunto que eu pausei ontem`
- `liga o anúncio da arte 2 da Drogaria X`
- `pausa a campanha inteira da Farmácia Y`
- `aumenta o raio do conjunto da Drogaria X para 5 km`
- `muda o fim do conjunto de vídeo para 31/01`
- `renomeia a campanha para OFERTAS JANEIRO`
- `separa o conjunto da Drogaria X em ABO, R$ 10 por conjunto`
- `duplica a campanha de Natal da Farmácia Y`
- `troca o texto do anúncio da arte 3 por: <texto novo>`
- `troca a imagem do anúncio 2 da Drogaria X pela arte nova desta pasta: <link>`
- `sobe a verba do conjunto de vídeo da Farmácia Y para R$ 15 por dia`
- `passa R$ 5 do conjunto A para o B, mantendo o total`

## O que volta

- Na carteira: uma tabela `Cliente | Ação | Número` e "Quais registro?". Você escolhe várias de uma vez.
- Num pedido direto: o que vai fazer em uma linha, com o número, e "Confirma?".
- Na verba, a prévia mostra antes e depois ("R$ 20 para R$ 30 por dia") e avisa quando a mudança é grande o
  bastante para reiniciar o aprendizado.
- Depois do sim, ele confirma quando a ação foi feita na conta.

## O que você pode mudar

O CPL alvo, quantos dias esperar antes de julgar um anúncio e o gasto mínimo para ter leitura. Veja em
[Minhas regras](minhas-regras.md). Pedido seu vale mais que a sugestão dele.

## Ainda não faz

Apagar. Pausar já tira do ar; se quiser apagar, faça no Gerenciador. Campanha que já terminou não religa: o
caminho é campanha nova pelo Subidor.

## O que vale saber

Raio vai de 1 a 80 km e vale para todos os pontos do mapa daquele conjunto. Data de fim no passado não vale, e o início só muda se o conjunto ainda não começou. Valem
para conjunto ativo ou pausado.

Trocar texto, título ou imagem mantém o mesmo anúncio, com o histórico de entrega. A imagem nova aparece em
miniatura antes do seu sim. Anúncio de vídeo não troca a arte: o caminho é subir um anúncio novo.

Separar em ABO cria conjuntos novos, cada um com a sua verba: os novos ligam e o original pausa. Não funciona em
campanha CBO. Duplicar copia campanha ou conjunto, e a cópia nasce pausada.

## Rotinas do calendário

- **Segunda:** chama o [Validade](validade.md) e sugere o [Estratégia](estrategia.md) para as contas mais fracas.
- **Dia 1 do mês:** sugere repetir o vídeo institucional que foi bem no mês anterior.
- **Dia 2 do mês:** chama a [Cobrança de saldo](cobranca-saldo.md).
