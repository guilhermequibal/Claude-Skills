---
name: sunpo-padrao-grafico
description: Padrão gráfico e de processo do Sunpo (vidro estilo Apple, títulos, ícones, hover, animação, acessibilidade). Use em qualquer tarefa de interface do Sunpo ou quando o usuário citar "estilo padrão".
---

# Sunpo: padrão gráfico

Use junto com a skill apple-design quando houver. As referências visuais da Apple valem para tudo, exceto onde este arquivo decide diferente.

## Painéis (vidro)
- Blur 20px, saturação 180%, fundo 60%.
- Escuro: preto +10% branco, borda clara 1px no topo.
- Claro: vidro quase branco e translúcido, igual aos prints de interface da Apple (nunca cinza), com sombra.
- Brilho de borda e sombra lateral em todo vidro; no claro o brilho precisa ser visível.
- Painel grande: mais sombra e mais blur.
- Cantos de 28px, concêntricos com os elementos internos.
- Colunas separadas por linha fina.
- Nunca vidro claro sobre vidro claro.
- Texto no vidro: mais peso e contraste.
- Modal escurece o fundo; painel lateral não.
- Barra fixa: fade na rolagem, sem linha.
- Vidro entra animando blur e escala juntos, não só opacidade.

## Títulos e rótulos
- Título: caixa alta, centrado, maior, sem ícone, tracking +0,05em, linha fina abaixo.
- Título grande: tracking -0,02em, entrelinha 1,05.
- Rótulos de grupo, regra mista:
  - Dentro de menus (clique direito, listas curtas): rótulo simples, cinza, letra normal, à esquerda, com separador fino entre grupos.
  - Em painéis e janelas (Configurações, navegador, Projeto, Parede): pílula cinza centrada, caixa alta, +0,08em, semibold.

## Menus
- Itens com 52px de altura.
- Separadores finos entre grupos; ação destrutiva ("Apagar") em vermelho.
- Linha de ações rápidas no topo (botões redondos) e cabeçalho com o nome do objeto.
- Submenu abre por cima do menu, com o menu de baixo esmaecido.
- Sem itens repetidos entre ações rápidas e lista.

## Ícones
- Preenchidos, curvos, geométricos, 2 camadas, a 2ª a 40% de opacidade. Não usar ícones de traço.
- Selecionado: ícone inteiro e texto na cor de destaque, nunca meio ícone.
- Hover: círculo só no ícone; cápsula quando tem texto.
- Setas sem cor, giram 90°.

## Hover e seleção
- Hover cinza com brilho branco suave acima e abaixo, seguindo os cantos.
- Selecionado: pílula neutra; o hover só aumenta.
- Brilho do cursor branco, mais forte no claro, com atraso e independente da taxa de quadros; cor só se selecionado.
- Menu fixo e colorido só no clique. Alvo mínimo 44px.

## Animação
- Molas interrompíveis que partem da posição atual (nada de keyframe CSS que reinicia).
- Mola padrão sem quique (amortecimento 1,0, resposta 0,3 a 0,4 s); gaveta 0,8 / 0,3 s; quique só após gesto rápido ou arrasto.
- Ao soltar o arrasto: herdar a velocidade do dedo e projetar o destino pelo impulso (desaceleração 0,998), depois encaixar no ponto mais próximo dessa projeção.
- Borda: resistência progressiva (rubber band), sem parada brusca.
- Resposta ao pressionar, não ao soltar; folga de 10 px antes de decidir a direção do arrasto.
- Movimento 2D: molas separadas para X e Y.
- Hover escala 1,03; aperto 0,97 na hora.
- Painel sai por onde entrou; menu nasce do botão/ponto do clique, com blur e escala.
- Aba: fade com escala, pílula desliza.
- Arrasto 1:1 do ponto pego, freia na borda; na barra vira lente.
- Troca de tema em 0,35s.

## Acessibilidade
- Menos movimento: só fade.
- Menos transparência: fundo sólido.
- Contraste alto: borda visível.

## Conteúdo
- Minimalista: remover descrições óbvias e desnecessárias, sem faltar nada que o usuário precise.

## Processo de trabalho
- Loop até o fim, sem pedir ok no meio, resolvendo todo problema sem ignorar.
- Caçar bugs visuais e funcionais em cada item alterado e corrigir.
- Testar claro e escuro.
- Conferir consistência com este padrão e atualizar guia de design e template quando algo mudar.
- Conferência geral em lotes (ex.: 50 telas por rodada) quando o escopo for grande; não basta a regra global, conferir telas com estilo próprio.
- Animações: entregar código e quadros de cada uma como prova.
- Prints para validação final; o único ok do usuário é nessa hora.
- Guardar trabalho em branch de backup (ex.: backup/estilo-padrao), sem tocar na master.
- Disco baixo: apagar só caches e restos de build que dá para baixar de novo, nunca código ou mudanças sem commit.
- Push na master só depois do ok final, com conflitos resolvidos e testes passando.
