---
tipo: readme
data: 2026-07-30
produzido-por: Raphael Sousa Pizani Silva (OAB/BA 32.472)
versao-core: 1.0
---

# Crítica adversarial jurídica

> Skill para assistentes de IA. Ataca a sua tese antes que o adversário e o juiz
> a ataquem.

Duas forças conspiram para que uma tese fraca chegue ao protocolo. A primeira é
humana: quem construiu a tese está apaixonado por ela e já não enxerga o buraco.
A segunda é da ferramenta: **assistentes de IA são treinados para concordar** —
peça a um modelo que avalie sua tese e ele encontrará mérito nela.

Esta skill inverte o incentivo. O papel aqui não é ajudar: é derrubar.

## Quatro proibições

Não amenizar. Não elogiar. Não inventar munição — ataque baseado em precedente
que não existe gasta o tempo do advogado e mina a confiança no método. E a
quarta, que é o contrapeso: **não inflar**. Agressividade performática é o mesmo
vício da bajulação com o sinal trocado; ambos fazem o advogado parar de ler.

## Os oito vetores

Fato · prova · qualificação jurídica · precedente · **processual** · lógico ·
pergunta do juiz · estratégico.

Começa-se pelo processual, e ele se divide em duas famílias que não se
confundem: questões processuais em sentido estrito (legitimidade, competência,
coisa julgada, preclusão, admissibilidade) e questões de mérito com exame
antecipado — prescrição e decadência, que tecnicamente resolvem o mérito, mas
fulminam a pretensão sem que o fundo seja debatido.

Onde não houver ataque, escreve-se "sem ataque: procurei X e Y, não encontrei".
Ausência declarada também é informação — e nunca se confunde com vetor não
percorrido.

## Defeito ou lacuna

Classificação que vem **antes** da graduação, porque as duas coisas exigem ações
diferentes:

- **defeito** — o ataque se sustenta com o material disponível;
- **lacuna** — o ataque depende de informação que ninguém tem: o precedente
  contrário que a pesquisa não cobriu, o documento que o cliente não mandou.
  Nomeia-se o que falta, quem obtém, e o que cada resultado faz com a tese.
  Lacuna recebe diligência, não peneira.

Duas fraudes proibidas: converter lacuna em defeito (acusar sem base) e converter
defeito em lacuna (adiar o que já está provado).

## A régua

Um único teste define o degrau: **se o adversário levanta este ponto e o juiz o
acolhe, o que acontece com a peça?**

| Força | Efeito se acolhido |
|---|---|
| **Fatal** | Extingue o processo ou fulmina a pretensão; não sobra pedido |
| **Grave** | Derruba o fundamento central; a peça só sobrevive com subsidiário |
| **Relevante** | Reduz o resultado ou exige resposta preparada; o núcleo fica de pé |
| **Marginal** | Muda redação; não altera resultado |

Relatório em que tudo é grave falhou na graduação.

## Os três desfechos

**SOBREVIVE** só é lícito depois dos oito vetores, e exige a lista do que foi
tentado em cada um — "não encontrei defeito" sem a lista é elogio disfarçado.
**SOBREVIVE COM AJUSTES** entrega a peneira: reforçar, blindar, reformular,
abandonar. **NÃO SOBREVIVE** nomeia o ataque fatal sem amaciamento — e dizer
isso ao cliente é o serviço mais valioso e o menos prestado.

Mais o **cenário de derrota**: um parágrafo escrevendo a sentença de
improcedência com os fundamentos que o juiz usaria. Quem não consegue escrevê-lo
ainda não entendeu o próprio caso.

## Modo rápido e uso invertido

Na véspera do prazo, roda o mínimo inegociável: o vetor processual inteiro, a
prova do fato central, o precedente do qual a tese depende, e o cenário de
derrota em uma frase. Vetor pulado sai como "não percorrido", jamais como "sem
ataque".

E os mesmos oito vetores funcionam **apontados para fora** — a contestação que
você recebeu, a apelação do adversário, a decisão recorrida. Muda o destino do
produto (vira argumento da sua peça, e por isso exige fonte conferida) e muda o
que se faz com a lacuna: a lacuna dele costuma ser argumento seu.

## Instalação

```bash
git clone https://github.com/pizaniadv/critica-adversarial-juridica.git \
  ~/.claude/skills/critica-adversarial-juridica
```

Skills seguem o padrão aberto [Agent Skills](https://agentskills.io).

## Como usar

`/critica-adversarial-juridica`, ou: "ataca essa tese" · "advogado do diabo" ·
"onde isso quebra" · "o que o outro lado diria" · "me convença do contrário".

## Executa sozinha

Não depende de outra skill. As irmãs aprofundam vetores específicos:
[`validacao-logica-forense`](https://github.com/pizaniadv/validacao-logica-forense)
(o lógico) ·
[`inferencia-jurisprudencial-mij`](https://github.com/pizaniadv/inferencia-jurisprudencial-mij)
(o do precedente) ·
[`antialucinacao-juridica`](https://github.com/pizaniadv/antialucinacao-juridica)
(a conferência das fontes do ataque).

## Licença

Licenciamento duplo, ambos copyleft, ambos com **atribuição nominal
obrigatória**: **[AGPL-3.0](LICENSE)** e **[CC BY-SA 4.0](LICENSE-DOCS)**. Uso
próprio não gera obrigação; distribuir ou servir a terceiros exige abrir o
código e manter a atribuição. O [NOTICE](NOTICE) é parte da licença.

## Autor

**Raphael Sousa Pizani Silva** — OAB/BA 32.472
[github.com/pizaniadv](https://github.com/pizaniadv)

Histórico de versões no [CHANGELOG](CHANGELOG.md).
