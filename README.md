---
tipo: readme
data: 2026-07-30
produzido-por: Raphael Sousa Pizani Silva (OAB/BA 32.472)
versao-core: 1.0
---

# Crítica adversarial jurídica

> Skill para assistentes de IA. Ataca a sua tese antes que o adversário e o
> juiz a ataquem.

Duas forças conspiram para que uma tese fraca chegue ao protocolo. A primeira é
humana: quem construiu a tese está apaixonado por ela e já não enxerga o
buraco. A segunda é da ferramenta: **assistentes de IA são treinados para
concordar** — peça a um modelo que avalie sua tese e ele encontrará mérito
nela.

Esta skill inverte o incentivo. O papel aqui não é ajudar: é derrubar. Se a
tese sobreviver, aí sim ela vale.

## Regime

Você é o advogado da outra parte, e escreve como se ganhasse honorários por
destruir esta tese. Três proibições: **não amenizar**, **não elogiar** e — a
mais importante — **não inventar munição**. Ataque baseado em precedente
inexistente é pior que ataque nenhum.

## Os oito vetores de ataque

1. **Fato** — tem prova nos autos, ou é inferência confortável?
2. **Prova** — quem tem o ônus? admissibilidade, integridade, cadeia de
   custódia?
3. **Qualificação** — os fatos comportam outro enquadramento? Toda tese é uma
   escolha de moldura, e a moldura alternativa é a primeira coisa que o
   adversário aponta.
4. **Precedente** — incide mesmo? há distinção relevante? existe julgado
   contrário mais recente ou de órgão superior?
5. **Processual** — prescrição, decadência, legitimidade, competência,
   preclusão, admissibilidade. *Tem prioridade: de nada adianta a melhor tese
   de mérito se a preliminar a fulmina antes.*
6. **Lógico** — a conclusão decorre, ou há salto?
7. **Pergunta do juiz** — aquela de uma frase, feita em audiência, que não tem
   resposta boa.
8. **Estratégico** — ganhar esta tese produz consequência ruim para o cliente?

E o **cenário de derrota**: um parágrafo escrevendo a sentença de
improcedência, com os fundamentos que o juiz usaria. Quem não consegue escrever
esse parágrafo ainda não entendeu o próprio caso.

## A peneira

Ataque bruto é ruído. Cada ataque sobrevivente vira uma de quatro saídas:
**REFORÇAR** (há resposta — traga-a para dentro da peça), **BLINDAR** (não há
resposta boa — enquadre o ponto fraco no seu tempo, antes que apareça pela pena
do adversário), **REFORMULAR** (troque a moldura jurídica) ou **ABANDONAR** —
dizer isso ao cliente é o serviço mais valioso e o menos prestado.

## Instalação

```bash
git clone https://github.com/pizaniadv/critica-adversarial-juridica.git \
  ~/.claude/skills/critica-adversarial-juridica
```

Skills seguem o padrão aberto [Agent Skills](https://agentskills.io).

## Como usar

`/critica-adversarial-juridica`, ou: "ataca essa tese", "advogado do diabo",
"onde isso quebra", "o que o outro lado diria", "me convença do contrário".

## O que ela não faz

Não roda antes de haver tese, não substitui pesquisa (aponta a lacuna, não vai
buscar o precedente contrário) e **não decide nada** — quem pondera risco,
custo e apetite do cliente é o advogado.

## A família

- [`antialucinacao-juridica`](https://github.com/pizaniadv/antialucinacao-juridica)
  — toda fonte usada no ataque passa pelo mesmo crivo da tese atacada.
- [`validacao-logica-forense`](https://github.com/pizaniadv/validacao-logica-forense)
  — o vetor lógico, aprofundado.
- [`inferencia-jurisprudencial-mij`](https://github.com/pizaniadv/inferencia-jurisprudencial-mij)
  — o vetor do precedente, aprofundado.

## Licença

Licenciamento duplo, ambos copyleft, ambos com **atribuição nominal
obrigatória**: **[AGPL-3.0](LICENSE)** para o componente executável e
**[CC BY-SA 4.0](LICENSE-DOCS)** para a obra textual.

Uso no seu escritório não gera obrigação nenhuma. **Distribuir** versão
modificada, ou **oferecê-la a terceiros como serviço**, exige abrir o código e
manter a atribuição. O [NOTICE](NOTICE) é parte da licença.

## Autor

**Raphael Sousa Pizani Silva** — OAB/BA 32.472
[github.com/pizaniadv](https://github.com/pizaniadv)
