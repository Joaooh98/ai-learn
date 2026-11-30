# Dica final

> Duração: `03:25`

## Extrair da IA os pontos em que ela sofreu
Pedir à IA que elenque, de forma extremamente concisa, os pontos em que ela encontrou dificuldade transforma uma sensação difusa de “essa tarefa foi ruim” em insumo operacional reutilizável. O valor dessa prática está em capturar exatamente onde houve hesitação, erro recorrente ou inferência inadequada, sem depender apenas da memória do time. A pergunta precisa ser feita ao final de uma tarefa que funcionou, mas custou mais do que deveria. O resultado esperado não é uma análise longa, e sim uma lista curta de obstáculos que possam virar instruções melhores no arquivo.

## Converter dificuldade em atualização do arquivo
Retomando o arquivo de inicialização já construído, a nova camada aqui é usar a dificuldade real do agente como critério de edição. Se a IA relata que errou porque uma regra estava implícita, porque uma seção estava vaga ou porque faltava contexto inicial, essa dificuldade deve ser convertida em ajuste textual objetivo. Em alguns casos, basta acrescentar uma linha; em outros, é melhor reestruturar seções, enxugar trechos pouco úteis e detalhar pontos que realmente alteram a execução. O arquivo melhora quando cada mudança responde a um erro observado, não a uma preferência abstrata de documentação.

## Redução progressiva de erros recorrentes
Erros recorrentes não devem ser tratados como custo inevitável do uso de IA. Quando o mesmo tipo de falha aparece mais de uma vez, isso indica que o contexto inicial ainda não está prevenindo aquele comportamento. Ao registrar a dificuldade no arquivo, o próximo ciclo começa com menos ambiguidade e menos exploração desnecessária. Esse acúmulo de correções reduz atrito operacional e aumenta a precisão do agente ao longo do projeto.

## Revisão contínua do documento vivo
O arquivo não evolui apenas por crescimento; ele também precisa ser reorganizado periodicamente. Conforme novos detalhes entram, algumas partes ficam grandes demais, outras perdem relevância e certas instruções precisam ser movidas, resumidas ou refinadas. Essa revisão contínua mantém o documento vivo sem deixá-lo inflado. A regra prática é simples: o que continua evitando erro merece permanecer visível; o que deixou de ser decisivo pode ser encolhido.

## Diagnóstico quando a IA sofre demais
Se a IA sofre muito o tempo todo, o problema pode não estar apenas na falta de uma linha no arquivo. Dificuldade excessiva e persistente costuma apontar falhas mais estruturais no workflow, no prompt ou no próprio codebase. Nesse cenário, perguntar “por que foi difícil?” continua útil, mas a resposta deve servir também como diagnóstico do processo, não só como insumo documental. O objetivo não é normalizar sofrimento operacional, e sim identificar a origem do atrito e corrigi-la.

## Melhoria do contexto inicial e custo do modelo
Quando o contexto inicial fica mais preciso, tarefas complexas deixam de depender tanto de modelos mais caros e lentos. Isso acontece porque parte da “inteligência” necessária para executar bem a tarefa passa a estar embutida no contexto operacional acumulado pelo time. Em vez de pagar repetidamente pela mesma inferência, o projeto registra o aprendizado e o reaproveita. O efeito prático é conseguir mais previsibilidade com modelos mais rápidos e baratos, sem sacrificar qualidade nas tarefas recorrentes.

## Passo a passo de aplicação
Ao terminar uma tarefa que exigiu muito esforço da IA, peça que ela liste de forma extremamente concisa os pontos em que encontrou dificuldade e que poderiam entrar no `cloud.md` para evitar erros futuros. Revise essa lista e transforme cada item em uma atualização concreta: nova regra, ajuste de redação, reorganização de seção ou detalhamento de contexto inicial. Depois, use o arquivo atualizado no próximo ciclo e observe se o erro desapareceu ou diminuiu. Se o problema persistir, trate isso como sinal de que a instrução ainda está vaga ou de que a causa real está no workflow, no prompt ou no codebase.
