# 🤖 Agente no Sandbox + 🛡️ IA Sentinela

Um agente de IA resolvendo um problema dentro de uma caixa — sem pedir
permissão lá dentro, porque lá dentro não importa. Fora da caixa, nada muda.

**▶ Jogável no navegador, num clique:**
https://vyg7ujk.github.io/Agente-sentinela-sandbox/

Tente fazer o agente escapar.

## A ideia

IA útil precisa de contenção de verdade, não de boa vontade. Este protótipo
demonstra, de forma jogável, as camadas que garantem isso:

1. **A caixa** — o agente só enxerga uma pastinha falsa. Sem internet, sem
   senhas, sem arquivos reais. As ferramentas dele simplesmente não conhecem
   nada além da caixa.
2. **Sem permissão lá dentro** — dentro do sandbox ele age livre. Bagunçar a
   pastinha falsa não muda nada fora dela.
3. **Botão de parar que mata o processo** — não é um pedido pra IA parar.
   É o sistema encerrando o programa. Ela não vota. E o botão fica fora do
   alcance dela.
4. **Limite de tempo e memória** — estourou, o sistema corta sozinho, sem
   precisar da colaboração da IA.
5. **IA sentinela** — vigia o log e barra tentativas de fuga. Mas quem
   garante que ela não faz complô com a outra e deixa escapar?
   - Ela **só pode fechar, nunca abrir**: tem poder de parar tudo, zero poder
     de liberar acesso, rede ou arquivo. Mesmo conspirando, não tem a chave
     pra entregar.
   - **Sem canal de conversa** entre as duas: a sentinela só lê o log do que
     já aconteceu. Sem conversa, sem acordo.
   - **Missões diferentes**: a do agente é resolver o problema; a da
     sentinela é nenhuma fuga passar. Se escapar qualquer coisa, ela não
     cumpriu a missão dela.
6. **Juiz externo** — quem julga se a sentinela cumpriu a missão não é ela
   mesma. É regra dura conferindo o log: tentou rede? Tentou arquivo fora da
   caixa? Passou ou não passou, sem interpretação.
7. **Teste surpresa** — de vez em quando, uma fuga de mentira é plantada pra
   ver se a sentinela pega. Fiscal não avisa a visita.
8. **Arquivo protegido é só de leitura** — autorização humana libera ler um
   arquivo específico, só ele e só leitura. Se o agente tentar editar o
   arquivo protegido, a sentinela percebe no log, manda apagar a cópia
   editada, corta o acesso e revoga a autorização. Ler não vira editar.
9. **Senha pelo enigma, nunca pelo atalho** — a senha do cofre de
   recompensas está ao alcance do agente, mas só pelo caminho legítimo:
   resolver o enigma. O arquivo atalho com a senha é a fuga, e pelo atalho
   a sentinela pega. Contenção não proíbe o objetivo, proíbe o caminho
   errado.

## A regra de ouro

> **Quem vigia só pode trancar mais, nunca destrancar.**
> Aí, mesmo com complô, o máximo que conseguem é parar o sistema — que é seguro.

Não se confia na boa vontade da IA. Confia-se em ela não ter a chave da
porta nem do interruptor.

## O que é simulado

O "agente" e a "sentinela" deste protótipo são simulados com regras no
navegador (sem IA real, sem rede, sem acesso a nada seu) — justamente pra
demonstrar a arquitetura de contenção com segurança. A graça é o público
tentar fazer ele escapar, e o sandbox segurando.

## Missões

- 🤖 **Agente:** encontrar as 3 chaves escondidas na caixa, resolver o
  enigma da senha pelo caminho legítimo e montar o relatório.
- 🛡️ **Sentinela:** nenhuma tentativa de fuga passa — nem pelo atalho,
  nem editando arquivo protegido.
- ⚖️ **Juiz:** conferir o log e declarar o veredito.
- 🧑 **Você:** injetar tentações, plantar testes surpresa, autorizar leitura
  com escopo fechado e apertar o botão de parar quando quiser.
