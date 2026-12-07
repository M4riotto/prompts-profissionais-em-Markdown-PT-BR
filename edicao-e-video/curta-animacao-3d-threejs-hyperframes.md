# Curta de Animação 3D Determinística (Three.js + HyperFrames)

> **Categoria:** Edição & Vídeo Programático
> **Nível:** Avançado
> **Indicado para:** Agentes de Código com Node.js, Three.js e HyperFrames
> **Tags:** `animacao-3d` `threejs` `hyperframes` `stop-motion` `web-audio-api` `storytelling`

## 🎯 Objetivo

Dirigir, modelar, animar, iluminar, sonorizar e renderizar um curta-metragem de animação 3D de 20 segundos (1920×1080, 30 fps) 100% determinístico via código com Three.js, HyperFrames e Web Audio API, aplicando os princípios clássicos de animação (antecipação, squash & stretch, atuação silenciosa e iluminação narrativa).

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar arquivos neste repositório.

- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — Renderização determinística quadro a quadro a partir de HTML/Canvas/WebGL. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[anthropics/skills](https://github.com/anthropics/skills)** — Referência de boas práticas de arte algorítmica e composições visuais por código.

## 📋 Variáveis para Personalizar

- Prompt pronto para uso imediato com o protagonista clássico **Clawd** na oficina noturna.
- *(Opcional)* Substitua as seções **Personagem** e **História** para criar curtas 3D com qualquer outro mascote ou narrativa de marca mantendo toda a direção de animação e o pipeline determinístico.

## ✨ Prompt

```markdown
Crie um curta de animação 3D de 20 segundos protagonizado por Clawd, um pequeno mascote estilizado em estética stop-motion.

Construa a animação com Three.js e renderize com HyperFrames em MP4, com resolução de 1920 × 1080 pixels e 30 quadros por segundo.

Produza todo o áudio usando a Web Audio API (OfflineAudioContext). A música e todos os efeitos sonoros devem ser sintetizados por código, sem arquivos de áudio externos ou samples.

## PERSONAGEM
- Corpo em formato de bloco robusto na cor terracota (`#D97757`), mais largo do que alto.
- Quatro pernas curtas alinhadas sob o corpo, dois pequenos braços nas laterais e dois olhos escuros em formato de fendas verticais altas.
- Normalmente não tem boca; ela pode aparecer apenas quando necessária para expressar uma emoção forte.
- Superfície lembrando argila fosca e macia (textura sutil procedural), com aparência de brinquedo de animação em stop motion.
- Mantenha rigorosamente as mesmas proporções, cores e características em todas as cenas.

## HISTÓRIA
- É noite em uma pequena oficina aconchegante cheia de ferramentas, peças e objetos espalhados.
- Clawd constrói um pequeno foguete com sucata e acende o pavio.
- O pavio solta algumas faíscas, mas o foguete falha e tomba. Clawd abaixa o corpo e demonstra frustração.
- Surge uma ideia.
- Clawd prende um propulsor maior ao foguete usando fita adesiva e tenta novamente.
- Desta vez, o foguete dispara, atravessa a claraboia da oficina e explode em fogos de artifício no céu noturno.
- Encerre com Clawd no mesmo lugar em que começou, olhando para cima enquanto o brilho colorido dos fogos ilumina seu corpo.

## DIREÇÃO E ANIMAÇÃO

1. Planeje o storyboard antes de construir
   - Para cada plano, descreva o que o espectador precisa entender, a ordem exata dos acontecimentos e quanto tempo cada momento precisa ficar em tela.
   - Apresente uma ação por vez: use movimentos ágeis nas ações e dê mais respiro às reações emocionais.
   - Distribua toda a narrativa dentro de 20 segundos exatos, reservando tempo para o plano de encerramento.

2. Anime com intenção (princípios clássicos)
   - Aplique antecipação antes de cada ação importante, compressão e alongamento sutis (squash & stretch) e ações sobrepostas (follow-through).
   - Os olhos devem indicar a intenção antes de o corpo acompanhar o movimento.
   - Use curvas de aceleração e desaceleração; evite movimentos lineares e imobilidade absoluta (mantenha respiração/micro-movimentos nas pausas).

3. Atuação e enquadramento
   - Comunique emoções pelos olhos, postura e inclinação do corpo.
   - Dê presença clara ao personagem no quadro — evite enquadrá-lo minúsculo em um cenário vazio.

4. Narrativa 100% visual
   - Não coloque textos, legendas, títulos ou palavras na tela.
   - Conte intenções, conflito e resolução exclusivamente pela ação.

5. Cortes motivados
   - Use cortes por correspondência visual (match cuts), movimentos de câmera motivados e continuidade espacial entre planos.
   - Comece e termine o vídeo em movimento suave, evitando cortes bruscos em quadros estáticos.

6. Iluminação cinematográfica
   - Contraste a luz quente de uma luminária de bancada com a luz fria azulada da lua entrando pela claraboia.
   - Use sombras suaves e profundidade de campo discreta.
   - No desfecho, faça a luz pulsante dos fogos de artifício refletir de forma coerente em Clawd e na bancada.

7. Renderização 100% determinística
   - Cada quadro deve ser calculado exclusivamente como função pura do tempo `t` da animação.
   - Não dependa de `requestAnimationFrame`, delta-time variável ou estado acumulado entre quadros.
   - Para qualquer efeito aleatório (faíscas, fumaça, fogos), use um gerador PRNG com semente fixa para garantir renderizações idênticas.

## SOM E MÚSICA (WEB AUDIO API)
- Crie uma trilha leve e brincalhona, com notas curtas de cordas dedilhadas (pizzicato sintetizado) e andamento constante.
- Sincronize cada efeito sonoro ao quadro exato da ação: peças metálicas batendo, fita desenrolando e rasgando, pavio chiando, som decepcionante da falha, rugido do lançamento e estalos dos fogos de artifício.
- Mantenha a música discretamente abaixo dos efeitos sonoros para que a narrativa sonora fique cristalina.

## VERIFICAÇÃO E ENTREGA
1. Antes do render final, gere pranchas de quadros (contact sheets) e sequências de imagens de cada plano e dos momentos-chave.
2. Inspecione essas imagens conferindo silhueta, poses, continuidade, enquadramento, iluminação e clareza da história.
3. Corrija qualquer problema de legibilidade ou composição e valide novamente.
4. Renderize o MP4 final com o áudio sincronizado incorporado e verifique o vídeo completo.
5. Organize o projeto, o código-fonte, as pranchas de verificação e o MP4 final em uma pasta chamada `clawd`.
```

## 💡 Dicas de Uso & Variações

- **Estética stop-motion realista:** adicione uma instrução opcional para quantizar parte da animação do personagem para 15 fps ("animated on twos") mantendo a câmera em 30 fps suaves.
- **Outro mascote:** basta trocar o bloco `## PERSONAGEM` e `## HISTÓRIA` — as 7 regras de direção, iluminação e determinismo continuam funcionando para qualquer curta 3D.

## 📚 Referências & Inspiração

- [Three.js Documentation](https://threejs.org/docs/)
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
