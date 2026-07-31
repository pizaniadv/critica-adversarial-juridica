# Changelog

Todas as alteracoes relevantes deste projeto sao documentadas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o
versionamento adota [Semantic Versioning](https://semver.org/lang/pt-BR/).

---

## [1.1.0] — 2026-07-30

Revisao adversarial completa da skill, feita em sessao independente, sob sete
eixos: autossuficiencia, executabilidade, tratamento da informacao faltante,
higienizacao, rigor juridico, calibragem e economia.

O eixo da autossuficiencia foi o mais produtivo do lote: nenhuma skill desta
familia pode remeter a conteudo que nao esteja no proprio arquivo, nem depender
de skill irma instalada. Cada uma executa sozinha.

### Alterado

- Regua de forca objetiva: um unico teste ("se o juiz acolhe, o que acontece com a peca?") define fatal, grave, relevante e marginal por efeito processual.
- Separacao entre DEFEITO (o ataque se sustenta com o material disponivel) e LACUNA (depende de informacao que ninguem tem), com as duas fraudes proibidas: acusar sem base e adiar o que ja esta provado.
- Veredito em tres desfechos, inclusive o desconfortavel: SOBREVIVE exige a lista do que foi tentado por vetor, e NAO SOBREVIVE nomeia o ataque fatal sem amaciamento.
- Modo rapido para vespera de prazo, com os vetores inegociaveis; vetor pulado sai como "nao percorrido", jamais como "sem ataque".
- Correcao juridica: prescricao e decadencia deixaram de figurar como preliminares — sao questoes de merito com exame antecipado.
- Uso invertido: os mesmos oito vetores apontados para a peca do adversario, com a diferenca de regime que isso impoe.

### Mantido

- Nome, tese central, identidade e voz da skill.
- Licenciamento duplo AGPL-3.0 + CC BY-SA 4.0, com atribuicao nominal
  obrigatoria nos termos do NOTICE.

---

## [1.0.0] — 2026-07-30

- Versao inicial da skill, higienizada para uso publico.
- Licenciada sob AGPL-3.0 (componente executavel) e CC BY-SA 4.0 (obra textual),
  com termo adicional de atribuicao pelo art. 7(b) da AGPL.
