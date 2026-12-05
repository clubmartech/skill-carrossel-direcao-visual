# Contexto do projeto — campos que esta skill usa

Esta skill é apoio de `carrossel`; usa o mesmo contexto (`CONTEXTO-DO-PROJETO.md` ou `CONTEXTO_PROJETO`) e o `marca.json` (`MARCA_CONFIG`).

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
|---|---|---|---|
| `marca.nome` | Assinatura e universo da cena | Empresa Exemplo | sim |
| `marca.config_visual` | Cores, fontes e logo que a ficha de cena respeita | `./marca.json` | sim |
| `marca.tom_de_voz` | Emoção e humor possíveis nas expressões | sóbrio com humor discreto | recomendado |
| `publico.principal` | Quem se reconhece na cena (situação, ambiente, objetos) | donos de padaria | recomendado |
| `canais.ativos` | Formato da capa e área segura do canal | Instagram 4:5, LinkedIn | sim |
| `operacao.repositorio_ativos` | Onde estão fotos de referência autorizadas e a biblioteca de prompts | `./ativos/carrosseis` | recomendado |
| `operacao.aprovacao` | Quem aprova imagem de pessoa real antes de publicar | a pessoa retratada | sim se houver rosto |

## Sem o campo

- **Sem foto de referência autorizada**: não gere rosto de pessoa real; proponha cena sem pessoa (objeto, mesa, mãos de manequim) ou peça a foto.
- **Sem `marca.json`**: derive provisoriamente conforme `carrossel/references/universo-sem-identidade.md` e registre como provisório.
- **Sem biblioteca de prompts**: use os estilos de exemplo desta skill como ponto de partida e salve o que for aprovado.
