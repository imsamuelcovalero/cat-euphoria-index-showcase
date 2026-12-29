![Cat Euphoria Index · sentimento diário do mercado americano e do Bitcoin](assets/banner.gif)

[Abrir dashboard ↗](https://cat-euphoria-index.vercel.app/) · [Estudo de caso ↗](https://imsamuelcovalero.vercel.app/projects/cat-euphoria-index) · [Arquitetura](#arquitetura) · [English](README.md)

O que um índice de sentimento diz quando parte dos dados está ausente? Criei o Cat Euphoria Index para mostrar, junto de cada leitura diária, quais observações estavam disponíveis e quando foram atualizadas.

> Este repositório documenta o sistema. O código da aplicação é privado.

## Arquitetura

Como uma leitura chega ao dashboard?

![Coleta em Go, persistência em PostgreSQL e publicação estática na Vercel](assets/pipeline.gif)

1. **Coleta.** Uma rotina diária em Go registra as observações de cada mercado.
2. **Persistência.** O PostgreSQL armazena as observações que sustentam cada leitura diária.
3. **Publicação.** O dashboard em React e TypeScript na Vercel lê um recorte estático preparado para uso público.

O navegador não recalcula o índice a partir de consultas em tempo real. Todos podem consultar o mesmo corte, mas uma publicação recente ainda pode incluir dados antigos. Por isso a interface mostra a data de atualização dos componentes.

## O que observar no beta público

Escolha uma data e compare o índice com seus componentes. Quais observações estavam disponíveis naquele dia? Quais já estavam defasadas ou fora do período selecionado?

![Dashboard do Cat Euphoria Index com leituras dos EUA e BTC](assets/dashboard.webp)

*Captura do dashboard público, sem atualização em tempo real.*

## Por que separar os sinais

O mercado americano e o Bitcoin operam em ritmos diferentes. Identifico o estágio de cada leitura para que um resultado preliminar não pareça um índice oficial.

| Leitura | Papel |
| --- | --- |
| Fear & Greed US | Índice diário oficial de sentimento do mercado americano. |
| Compra/Venda US | Diagnóstico complementar de assimetria. |
| Fear & Greed BTC | Leitura diária preliminar para um mercado que opera 24 horas por dia. |
| Compra/Venda BTC | Sinal candidato avaliado separadamente do índice principal. |

O Crises Index é experimental e fica fora do índice principal. O Bitcoin Market Lab exibe observações já registradas, sem criar uma nova pontuação ou coleta.

**Limites.** As leituras fornecem contexto de pesquisa. Não preveem reversões de mercado nem recomendam operações.

---

Samuel Covalero · [Portfólio](https://imsamuelcovalero.vercel.app/) · [Banner estático](assets/banner.png) · [Diagrama estático](assets/pipeline.png)
