---
name: carrossel-direcao-visual
description: "Apoio à skill carrossel para adaptar os estilos visuais salvos: intenção de cena, expressão, perspectiva e relação entre fotografia e texto em páginas de carrossel. Use apenas no contexto explícito de carrossel ou ao citar estilos/efeitos de capa salvos (E01–E10 e efeitos de capa). Não assume imagem avulsa, capa de artigo, identidade de marca, componentes gráficos, apresentação ou vídeo."
metadata:
  content_type: carrossel
  role: apoio-especializado
  owner_skill: carrossel
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`) e pelo `marca.json` (`MARCA_CONFIG`). Campos que ela usa: `marca.nome`, `marca.config_visual`, `marca.tom_de_voz`, `publico.principal`, `canais.ativos`, `operacao.repositorio_ativos`, `operacao.aprovacao`. Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Direção visual de carrosséis

Aplicar o estilo escolhido à mensagem de cada página. Para estrutura e progressão, consultar [estruturas](../carrossel-estruturas/SKILL.md); para compor/exportar, seguir [carrossel](../carrossel/SKILL.md).

Consultar [sistemas visuais de exemplo](references/sistemas-visuais.json) (dez estilos E01–E10, cada um com contexto, design e direção de imagem) e [efeitos de capa](references/efeitos-capa.json) para recursos tipográficos. São **exemplos de método**: adapte-os à identidade do projeto. Os prompts completos e as cenas de cada estilo ficam na biblioteca de prompts do seu projeto (ver `carrossel/references/biblioteca-de-prompts.md`); decisões posteriores e o catálogo atualizado prevalecem.

## Papel e fontes de decisão

Tipo de conteúdo atendido: **imagens e composição dentro de um carrossel**. Entrada: funções de página, mensagem, identidade já resolvida e referências escolhidas. Saída: ficha criativa por cena com intenção, expressão, ação, plano, área livre e relação com o texto; não é um executor de imagens, um brand book ou um catálogo de componentes.

Consultar [responsabilidades por conteúdo](references/responsabilidades.md) para as passagens. As fontes canônicas são as skills irmãs da suíte e os arquivos de identidade do projeto:

- `identidade-de-marca` resolve universo e fonte oficial (`marca.json` e guia de marca); o guia de uma identidade pessoal, se existir, fornece o contexto da pessoa. Usar os valores vigentes, sem promover os hex/fontes do exemplo salvo a regra permanente. Referência estilística não troca a marca.
- `componentes-visuais-layout` resolve posição, palco, tokens aplicados e componentes. Recebe a função visual definida nesta ficha e entrega a especificação ao executor existente.
- `acervo-de-midia` localiza mídia e registra origem; geração/edição raster usa o fluxo e a ferramenta de imagem disponíveis, incluindo `imagegen`, conforme o ambiente e o pedido. Esta skill só fornece a direção criativa.
- `carrossel` integra os resultados, revisa a sequência inteira e exporta.

Nos estudos salvos, preservar a distinção pessoal/institucional. Aplicar uma complementar coerente por sequência junto dos neutros, conforme briefing e identidade vigente. Cor, luz e cenário acompanham a escolha; a cor primária da marca pontual quando couber, sem introduzir várias cores concorrentes.

**Referência visual de terceiro:** ler por composição, hierarquia, paleta, luz, tipografia e sensação, e separar o que é princípio reutilizável (caminho de leitura, contraste, ritmo entre páginas) do que identifica o original (logotipo, texto, personagem, ilustração assinada, combinação de cor e fonte característica). Só o princípio entra na ficha, já traduzido para a identidade vigente; o elemento distintivo fica fora. Registrar a referência como consulta, com origem, e oferecer uma alternativa de composição.

## Imagem nasce do argumento

Quando o briefing pedir novas cenas, usar a fotografia autêntica fornecida como referência do rosto quando a pessoa retratada (com autorização de imagem) aparecer; corpo, roupa e cenário podem ser novos. Quando o pedido for reutilizar ou editar uma fotografia existente, preservar esse escopo. Separar referência de identidade de referência de estilo. Não usar uma imagem gerada como única prova da identidade.

Planejar por cena: intenção → expressão → ação → objeto narrativo → plano/ângulo → luz/materialidade → área livre para texto → relação com as páginas vizinhas. Relacionar a expressão ao conteúdo, evitando sorriso genérico em qualquer mensagem:

| Mensagem | Expressão e ação possíveis |
| --- | --- |
| Sobrecarga | Preocupação contida; comparar pedidos ou pastas |
| Investigar | Dúvida e atenção; examinar cartões, lentes ou registros |
| Contradição | Estranhamento e humor discreto; conferir o combinado |
| Escolher | Firmeza tranquila; apontar ou percorrer um caminho |
| Delegar | Confiança e encorajamento; oferecer uma chave ou passagem |
| Aprender/continuar | Curiosidade, descoberta ou alegria tranquila; ler e testar |

Alternar plano aberto, médio, detalhe, três quartos e vista superior conforme o conteúdo. Preservar cabeça e mãos, evitar cortes acidentais do personagem e manter a anatomia natural. Comparar cada rosto com a referência autêntica; registrar dúvida e corrigir desvios observáveis, sem alegar fidelidade biométrica garantida.

## Integrar fotografia, texto e objetos

Fotografia deve compor o cenário integral, com bordas naturais e transições graduais para o fundo. Sustentar leitura por luz/sombra ampla e suave na imagem, sem placas escuras flutuantes atrás de parágrafos. Planejar espaço real para o texto; reposicionar ou reescrever antes de encobrir rosto, mãos ou o objeto que explica a cena.

Objetos, fotografias abstratas e componentes devem explicar mecanismos. Exemplos aprovados: prisma/análise, chave/autonomia, fio/continuidade, clipe/organização. Propor objetos com transparência em páginas próprias de aplicação quando ajudarem a explicação; a implementação do componente segue `componentes-visuais-layout`. Não espalhar ícones sobre retratos. Nem todo post precisa de tags. Evitar efeitos exagerados, néon gratuito e decoração sem função.

Variar escala, peso, itálico, contorno e camadas com legibilidade. Texto atrás da pessoa exige máscara limpa; fotografia nas letras pode usar cenário/objeto. Os efeitos contorno e profundidade são os de uso mais seguro; os demais são opções de avaliação, e nenhum efeito é aprovado por associação a outra peça. Adaptar fontes e cores ao universo atual (`marca.json`).

## Produzir e conferir

Passar a ficha de cena ao fluxo de mídia e à skill imagegen quando forem necessárias geração ou edição raster. Não introduzir um segundo gerador ou uma nova ordem de aprovação. Gerar a fotografia sem texto quando a tipografia for composta depois; guardar prompt e origem internamente, sem rótulo de geração por IA na arte.

Entregar a ficha e os prompts visuais por cena, indicando a função dos componentes necessários para a skill responsável especificá-los. Após a composição, inspecionar todas as páginas exportadas: rosto, anatomia, cortes, contraste, espaço de texto, objetos e continuidade. Se o usuário pediu criar, continuar até o resultado visual e os arquivos finais, conforme a skill carrossel.

## Conecta com

| Necessidade | Skill |
| --- | --- |
| Sequência e função de cada página | [carrossel-estruturas](../carrossel-estruturas/SKILL.md) |
| Composição, revisão da sequência e exportação | [carrossel](../carrossel/SKILL.md) |
| Localizar, gerar ou editar a fotografia | [acervo-de-midia](../acervo-de-midia/SKILL.md) |
| Universo, cor, fonte e autoria | [identidade-de-marca](../identidade-de-marca/SKILL.md) |
| Componente e posição do texto | [componentes-visuais-layout](../componentes-visuais-layout/SKILL.md) |
