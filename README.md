# carrossel-direcao-visual

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Design e visual**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Apoio à skill carrossel para adaptar os estilos visuais salvos: intenção de cena, expressão, perspectiva e relação entre fotografia e texto em páginas de carrossel. Use apenas no contexto explícito de carrossel ou ao citar estilos/efeitos de capa salvos (E01–E10 e efeitos de capa). Não assume imagem avulsa, capa de artigo, identidade de marca, componentes gráficos, apresentação ou vídeo.

**Quando usar.** Veja o `description` no SKILL.md.

**Quando não usar.** —

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Chame depois que a sequência de páginas estiver definida (por exemplo, pela skill carrossel-estruturas) e a identidade visual resolvida.
2. Envie a função e a mensagem de cada página, o canal e, se houver pessoa na cena, a foto autêntica autorizada como referência de rosto.
3. Peça a ficha de cena por página: intenção, expressão, ação, plano, luz, área livre para texto e relação com as páginas vizinhas.
4. Encaminhe a ficha ao fluxo de mídia/geração e confira as imagens finais (rosto, anatomia, cortes, contraste) antes de compor.

## Exemplo

**Pedido ao agente:**

> Direção visual para um carrossel de 6 páginas sobre delegar tarefas numa agência de viagens em São Paulo, com a fundadora aparecendo nas páginas 1, 3 e 6.

**O que você recebe:**

Seis fichas de cena: p1 plano médio, expressão de firmeza tranquila, mesa com roteiros, área livre à esquerda; p3 detalhe das mãos oferecendo uma chave (delegar), continuidade de cenário com a p2; p6 plano aberto, sorriso discreto de conclusão. Objetos explicam o mecanismo (chave = autonomia), um efeito de capa de contorno sugerido e aviso de que o rosto deve ser comparado com a foto original após a geração.

## O que vem no repositório

```
SKILL.md
agents/
  openai.yaml
references/
  contexto-do-projeto.md
  efeitos-capa.json
  interface.md
  responsabilidades.md
  sistemas-visuais.json
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `publico.principal` | quem compra/usa, em uma frase |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.aprovacao` | quem aprova antes de publicar |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-carrossel-direcao-visual
cd skill-carrossel-direcao-visual
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `carrossel-direcao-visual` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`acervo-de-midia`](https://github.com/clubmartech/skill-acervo-de-midia)
- [`carrossel`](https://github.com/clubmartech/skill-carrossel)
- [`carrossel-estruturas`](https://github.com/clubmartech/skill-carrossel-estruturas)
- [`componentes-visuais-layout`](https://github.com/clubmartech/skill-componentes-visuais-layout)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
