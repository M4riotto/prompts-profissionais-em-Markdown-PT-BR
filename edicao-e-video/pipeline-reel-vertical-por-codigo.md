# Pipeline Autônomo de Edição de Vídeo Vertical 9:16 por Código

> **Categoria:** Edição & Vídeo Programático
> **Nível:** Avançado
> **Indicado para:** Agentes de Código com execução local (Claude Code, Antigravity, Cursor, Codex)
> **Tags:** `edicao-de-video` `hyperframes` `ffmpeg` `reels` `tiktok` `shorts` `audio-sintetizado`

## 🎯 Objetivo

Transformar uma gravação bruta falando para a câmera + áudio limpo em um vídeo vertical 9:16 (1080×1920, 60 fps) completo e pronto para publicar como Instagram Reel, TikTok ou YouTube Short — executando 100% do pipeline por código (sincronização, corte inteligente por tomada, detecção de contato visual, 3 layouts dinâmicos, motion graphics, legendas, síntese de música/SFX e masterização em -14 LUFS).

## 🔗 Skills Recomendadas (via link)

> Referência direta por link — não é necessário baixar arquivos neste repositório.

- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** — Framework open-source e conjunto oficial de Agent Skills (`/hyperframes`, `/hyperframes-cli`, `/media-use`) para composição HTML/CSS/GSAP e renderização determinística em MP4. Comando opcional: `npx skills add heygen-com/hyperframes`.
- **[skills.sh](https://skills.sh)** — Registro oficial de skills para agentes (`npx skills find hyperframes`).

## 📋 Variáveis para Personalizar

- Coloque na pasta do projeto:
  1. O arquivo de vídeo bruto da câmera.
  2. O arquivo de áudio limpo da voz.
- *(Opcional)* Ajuste na seção **Direção Visual / Tipografia e Cores** a paleta, a fonte ou o nome de produtos específicos mencionados no vídeo.

## ✨ Prompt

```markdown
Transforme minha gravação bruta falando para a câmera em um vídeo vertical 9:16 finalizado e pronto para publicar como Instagram Reel, TikTok ou YouTube Short.
Execute todo o processo por código, usando FFmpeg, Python, Node e HyperFrames. Não utilize aplicativos de edição de vídeo.

Sintetize por código toda a música e todos os efeitos sonoros. O áudio da minha voz será fornecido, mas não haverá arquivos externos de música ou efeitos.

Você pode instalar as dependências necessárias dentro deste projeto, incluindo pacotes npm na pasta do projeto e pacotes Python em um ambiente virtual local. Nunca instale programas globalmente no sistema.

## AUTONOMIA
- Execute todas as etapas até exportar `final.mp4`, sem solicitar esclarecimentos adicionais.
- Tome as decisões necessárias sobre seleção de tomadas, layouts, divergências entre fontes e interfaces que não conseguir capturar. Escolha a melhor solução disponível, continue trabalhando e registre as decisões no relatório.
- Se uma ferramenta ou método falhar, tente uma alternativa. Uma ferramenta ausente não é motivo para interromper: instale localmente ou use outra abordagem.
- Se a interface real de um produto exigir login, reconstrua uma representação fiel a partir de capturas públicas ou documentação e identifique essa reconstrução no relatório.
- Se não houver título de capa, crie um com base no gancho inicial.
- Interrompa antecipadamente apenas se os arquivos de entrada estiverem ausentes ou ilegíveis.

## ENTRADAS
1. Vídeo da câmera disponível na pasta do projeto.
2. Áudio limpo da voz disponível na pasta do projeto.
3. Título da capa a ser criado por você (caso não fornecido), exibido apenas no quadro 0.

## ENTREGAS
Organize tudo em uma nova pasta chamada `edit`. Entregue:
1. `final.mp4` em 1080 × 1920 pixels, 60 quadros por segundo, vídeo H.264 em alta qualidade e áudio AAC estéreo a 48 kHz.
2. `stems/voice.wav`.
3. `stems/sfx.wav`.
4. `stems/riser.wav`.
5. `stems/music.wav`.
6. Um relatório curto (`report.md`) com todas as informações especificadas ao final.

Todas as faixas WAV devem ter a duração completa do vídeo e permanecer sincronizadas, permitindo remixagem posterior.

---

## 1. SINCRONIZAÇÃO E TRANSCRIÇÃO
- Compare o áudio da câmera com o áudio limpo por correlação cruzada, convertendo ambos temporariamente para mono a 16 kHz.
- Encontre o deslocamento temporal entre as gravações e confirme com um pico claro de correlação.
- A partir dessa etapa, use apenas o áudio limpo. Descarte o áudio da câmera da montagem final.
- Transcreva o áudio limpo com marcações de tempo por palavra, usando a transcrição do HyperFrames, Whisper ou uma alternativa equivalente.
- Agrupe as palavras em tomadas e identifique as diferentes tentativas de cada frase.

## 2. SELEÇÃO E CORTE
- Eu repito as frases até ficar satisfeito. Portanto, preserve a ÚLTIMA tomada completa de cada frase.
- Use uma tomada anterior somente quando a última apresentar um defeito audível nas palavras, como gagueira, palavra cortada, palavra incorreta ou reinício no meio da frase. Registre cada substituição no relatório.
- Remova reinícios, autocorreções, expressões de preparação como "ok", sílabas soltas e comentários murmurados após uma tomada.
- Preserve aproximadamente 40 ms antes da primeira palavra de cada trecho.
- Reduza silêncios superiores a aproximadamente 250 ms, dentro das frases ou entre elas, para cerca de 120 ms. Preserve pausas curtas e naturais.
- Determine o final real de cada frase pelo áudio, sem depender apenas do término indicado pela transcrição.
- Use como referência a última janela RMS de 10 ms com nível igual ou superior a -35 dB. Se houver um trecho superior a aproximadamente 150 ms abaixo de -32 dB, examine se a fala já terminou antes e corte no término verdadeiro.
- Os cortes de imagem devem ser secos, exatamente nas junções planejadas.
- Nunca aplique zoom, aproximação ou movimento artificial ao meu vídeo de câmera.
- Antecipe apenas o áudio de cada nova frase: ele deve começar 50 ms antes do corte correspondente de imagem, criando um J-cut.
- Mantenha a cauda da frase anterior em volume normal até ela atingir o ruído de fundo. Depois, aplique uma saída gradual de 170 ms, sem ultrapassar o início do próximo som.
- Nenhuma junção pode conter um silêncio superior a 150 ms. Resolva intervalos excessivos cortando antes ou sobrepondo as caudas adequadamente. Nunca acrescente silêncio para corrigir uma junção.
- Defina `END` como o final exclusivo da faixa de voz, imediatamente após seu último quadro. Todas as camadas devem terminar exatamente em `END`.

## 3. CONTATO VISUAL
- Inspecione aproximadamente oito quadros de cada tomada selecionada.
- Ao detectar uma virada de cabeça, examine também quadros em intervalos de 100 ms ao redor desse movimento.
- Mostre minha câmera somente enquanto eu estiver olhando para a lente.
- Se eu desviar o olhar no meio da frase, esconda a câmera a partir do último quadro em que ainda estou olhando para a lente.
- Divida o trecho na fronteira de palavra mais próxima antes do desvio e transforme o restante em uma composição totalmente visual.
- Uma tomada lida fora da câmera durante toda a fala deve usar composição totalmente visual.

## 4. OS TRÊS LAYOUTS
Use uma tela de 1080 × 1920 pixels. Todo vídeo deve alternar entre os três layouts abaixo, com cortes secos nas junções:

### A. Câmera em tela cheia
- Use meu vídeo preenchendo a tela por recorte proporcional.
- Se a fonte for horizontal, preserve a faixa central necessária para preencher o formato vertical.

### B. Composição dividida (câmera inferior com cabeça ultrapassando o cartão)
- Coloque uma composição gráfica de 1080 × 1920 atrás de todos os elementos.
- Mantenha o conteúdo principal dessa composição entre `y = 40` e `y = 900`. A borda inferior do elemento principal deve ficar entre `y = 880` e `y = 900`.
- Sobre essa composição, coloque um cartão de câmera com:
  - Largura: 1210 px | Altura: 864 px
  - Posição: `x = -65`, `y = 1200`
  - Raio dos cantos: 200 px, com aparência de superelipse.
  - O cartão deve ultrapassar as bordas esquerda, direita e inferior da tela.
- Para vídeo de origem 16:9, redimensione a imagem para 1890 × 1063 px e posicione em `x = -405`, `y = 1008`, mostrando-o pelo recorte da janela do cartão.
- Acima da borda superior do cartão, mostre apenas cabeça e ombros usando uma versão do mesmo quadro com fundo removido (remoção de fundo do HyperFrames ou equivalente).
- Na borda superior do cartão, suavize a máscara alfa em aproximadamente 40 px e mantenha alinhamento exato entre as duas versões do vídeo.
- A máscara e o cartão devem usar exatamente o mesmo quadro de origem em cada instante; confira o alinhamento em movimentos rápidos da cabeça.
- Se o vídeo de origem for vertical, adapte a geometria para manter o mesmo resultado e confirme que a cabeça ultrapassa a borda superior do cartão.

### C. Composição totalmente visual
- Use uma composição gráfica ocupando a tela inteira.

### Regras de distribuição dos layouts
- O gancho inicial (primeira frase) deve usar sempre o layout dividido.
- O encerramento (a partir da frase de chamada para ação) deve usar sempre a câmera em tela cheia.
- Frases dirigidas diretamente ao espectador, opiniões e frases de impacto devem usar câmera em tela cheia, desde que haja contato visual.
- Gravações de tela, páginas de notícias e interfaces que precisam de aproximação interna devem usar composição totalmente visual.
- Uma captura isolada, um cartão, um logotipo ou uma lista curta devem usar o layout dividido.
- Nenhum trecho contínuo deve ultrapassar aproximadamente 8 segundos.
- Dois trechos consecutivos não podem usar o mesmo layout.
- Os três layouts devem aparecer no vídeo.
- Antes de construir os gráficos, escreva uma tabela cobrindo o intervalo de `0` até `END`, indicando início, fim, layout e conteúdo.

## 5. COMPOSIÇÕES GRÁFICAS
Use HyperFrames e crie uma composição por trecho. Se houver suporte a subagentes paralelos no ambiente, você pode distribuir composições independentes mantendo uma única direção visual e revisando o resultado integrado.

### Direção visual
- Estética de tecnologia sofisticada: ambiente claro de cartões brancos flutuantes com câmera virtual deslocando-se entre eles.
- Fundo radial quase branco: `#FFFFFF` no ponto (50% largura, 36% altura), chegando a `#F3F3F0` nas bordas.
- Não use grades, esferas decorativas ou áreas escuras.
- Sombra de três camadas em cada objeto elevado:
  - Camada 1: `y = 60px`, blur `120px`, `rgba(24,24,32,0.16)`
  - Camada 2: `y = 24px`, blur `48px`, `rgba(24,24,32,0.10)`
  - Camada 3: `y = 4px`, blur `10px`, `rgba(24,24,32,0.06)`
- Raios de canto: Cartões de mídia `3%` da largura | Documentos `40px` | Blocos `72px` | Telefones `84px`.

### Tipografia e cores
- Fonte: **Poppins** em toda a composição gráfica.
- Títulos: `96px` (peso 700) | Subtítulos: `52px` (peso 700) | Corpo: `30px` (peso 400). Nenhum texto gráfico abaixo de `30px`.
- Paleta:
  - Texto principal: `#111111`
  - Terracota (preenchimentos): `#D97757`
  - Terracota (texto sobre branco): `#B25730`
  - Faixa de destaque: `#FBEEE8`
  - Verde (confirmações): `#34C759`
  - Vermelho (carimbos): `#FF3B30`

### Movimento da câmera virtual
1. Deslocamento suave com `sine.inOut` e variação máxima de escala de `0.04`.
2. Passagem de ~0,5 s para o próximo item (`power3.inOut`), iniciada 0,25 s antes da palavra que o nomeia.
3. Aproximação de 1,2 a 2 s ao cartão mencionado (`power2.inOut`), chegando a ~1,6× a escala inicial.
4. Recuo de 1 a 2 s para revelar contexto.
5. No máximo um movimento rápido por trecho (`0.45s` saída em `power3.in` e `0.6s` chegada em `power3.out`).
- No quadro 0 de cada trecho, a composição deve estar estável, nítida e com a câmera em repouso.

### Profundidade de campo e desfoque de movimento
- Mantenha nítido o cartão em destaque; cartões secundários podem receber até `14px` de desfoque e redução de destaque de ~30% durante passagens, retornando a até `9px` e opacidade ~40% ao encerrar uma aproximação. Nunca desfoque palavras que o espectador precisa ler.
- Desfoque de movimento proporcional à velocidade da câmera: `sigma = 0.29 × velocidade × 0.75 / 60`, limitado a `40px`. Renderize gráficos a 240 fps e combine grupos de 4 quadros para obter 60 fps por mistura temporal no FFmpeg. Um quadro parado e desfocado é erro.

### Representação das ações, fontes e áreas seguras
- Anime a ação mencionada na fala em vez de repetir a narração em listas estáticas.
- Ao apresentar um produto pelo nome, mostre primeiro o logotipo oficial (grande e centralizado) e depois sua interface executando a ação (escalando a janela entre 1,15× e 1,4× por 0,4 a 0,7 s em `power2.inOut`, com a câmera do ambiente parada). Mostre terminal apenas se a fala tratar explicitamente do terminal.
- Todo fato, lançamento, declaração, número ou manchete citado deve exibir a captura real da fonte em moldura fixa (`x=24, y=200, w=1032, h=1040, radius=36px`, com sombra padrão), apoiada sobre uma cópia ampliada/suavizada atrás (`blur=40px, saturation=0.7, brightness=1.05` + camada branca a 72% de opacidade). Verifique cada dado numérico em 2+ fontes confiáveis e registre divergências no relatório sem reforçar dados incorretos nos gráficos.
- Áreas seguras:
  - Totalmente visual: borda inferior do elemento principal entre `y = 1200` e `y = 1230`.
  - Layout dividido: conteúdo entre `y = 40` e `y = 900`, suavizando a saída do gráfico a partir de `y = 900` por 160 px.
  - Mantenha cada cena simples (1 assunto dominante + no máximo 1 elemento de apoio). Inspecione uma prancha de quadros de cada composição antes de utilizá-la.

## 6. CAPA, LEGENDAS E CHAMADA PARA AÇÃO

### Capa (apenas quadro 0)
- Título em Poppins Bold, `110px`, preto, sobre caixa branca arredondada (`radius ~2.8%`, padding lateral `~50px`, sombra suave).
- Centralizado verticalmente em ~13% da altura da tela (para 2 linhas, aproximadamente `y = 262` a `y = 603`).
- No quadro 0, mantenha todos os elementos gráficos da introdução abaixo de `y = 620`.

### Legendas
- Geradas a partir dos tempos por palavra da faixa FINAL de voz (pós-cortes), começando em ~17 ms para manter o quadro 0 limpo.
- 1 a 3 palavras por bloco.
- Estilo padrão: Poppins Bold `74px`, branco, contorno preto `10px`, sem caixa de fundo.
- A cada 2 ou 3 blocos normais, destaque 1 ou 2 palavras semanticamente relevantes (produto, número, benefício, palavra da CTA) em fonte serifada estilo Instrument Serif negrito/itálico, amarelo `#FFFF00`, mesmo tamanho e contorno. Nunca use dois destaques consecutivos nem destaque artigos/preposições/conjunções.
- Posicionamento fixo por trecho (nunca cobrindo rosto, borda do cartão ou conteúdo principal):
  - Layout dividido: `y = 941` a `y = 1114`
  - Câmera tela cheia e maioria das composições visuais: `y = 1267` a `y = 1536`
  - Composição visual com conteúdo inferior: `y = 365` a `y = 634`
  - Encerramento: `y = 1037` a `y = 1306`

### Cartão de Chamada para Ação (CTA)
- Exibido apenas no encerramento: `x = 43, y = 1344, w = 994, h = 276`.
- Única caixa de comentário centralizada sobre fundo transparente com avatar genérico, digitando a palavra da CTA com cursor piscante e animando o clique em publicar. Sem painéis extras, textos de plataforma ou pedidos de DM.

## 7. ÁUDIO (SINTETIZADO POR CÓDIGO)
Sintetize com NumPy/SciPy ou Web Audio API (`OfflineAudioContext`). Som limpo, moderno e sofisticado:
- **Voz (`stems/voice.wav`):** faixa montada com J-cuts, normalizada para `-14 LUFS` integrados.
- **SFX (`stems/sfx.wav`):** apenas para eventos visuais reais (clique suave, tecla discreta, sequência de digitação/dados, impacto abafado de chegada de cartão, sinal delicado de 2 notas para confirmação, som suave de passagem apenas em movimentos rápidos — máx. 1 por trecho e 3 no vídeo, alternando 3–4 variações, pico no meio exato do movimento). Sem SFX em trocas de layout ou zooms suaves. Níveis relativos ao pico da voz: cliques/impactos/confirmações `-10 dB`, passagens `-9 dB`, teclas/dados `-16 dB`.
- **Riser da introdução (`stems/riser.wav`):** som grave crescente de 2–3 s terminando exatamente na junção entre o gancho e o primeiro ponto, pico `-14 dB` abaixo do pico da voz. Único som crescente até um corte.
- **Música (`stems/music.wav`):** instrumental original, eletrônica minimalista e acolhedora, 100–120 BPM, sem melodia competindo com a voz. Primeira batida no quadro 1 (fade-in de apenas 5 ms), fade-out de 800 ms no final, volume constante sem ducking em torno de `-24 LUFS` integrados (~10 LU abaixo da voz).
- **Master:** soma das 4 faixas buscando `-14 LUFS` integrados e pico verdadeiro máximo de `-1 dBTP` (limitador transparente apenas se necessário). Meça todas as faixas e o master com o filtro `ebur128` do FFmpeg.

## 8. MONTAGEM, RENDERIZAÇÃO E VERIFICAÇÃO FINAL
- Monte todas as camadas de acordo com a tabela de cortes até `END` exato (sem quadro branco, cabeça congelada, sobra de imagem ou silêncio final).
- Inspecione quadros reais e uma prancha de quadros do vídeo completo verificando: cortes exatos, alinhamento da cabeça recortada desde o 1º quadro dos trechos divididos, legendas sem sobreposição, alternância do amarelo, áreas seguras, ausência de grades/áreas escuras e capa limpa no quadro 0.
- Verifique o áudio: sincronismo de SFX e riser, silêncio máximo de 150 ms por junção, loudness (±0,5 LU) e pico verdadeiro dentro do limite.
- Corrija qualquer falha e renderize novamente antes da entrega.

## RELATÓRIO FINAL (`edit/report.md`)
Inclua obrigatoriamente:
1. `END` em milissegundos.
2. Tabela completa dos trechos (início, fim, layout e conteúdo).
3. Tomadas escolhidas, frases sem repetição e substituições feitas (com o conteúdo descartado).
4. Descrição de cada composição gráfica.
5. Fatos verificados com respectivas fontes.
6. Divergências entre a fala e as fontes.
7. Lista de efeitos sonoros com timestamps.
8. LUFS integrados e pico verdadeiro (dBTP) de cada stem e do master.
9. Reconstruções de interface, alternativas técnicas e decisões tomadas.
10. Resultado detalhado da verificação final.
```

## 💡 Dicas de Uso & Variações

- **Variação de identidade visual:** troque apenas a seção **Tipografia e Cores** para adaptar o pipeline à identidade da sua marca mantendo toda a engenharia de cortes, áudio e layouts intacta.
- **Performance de renderização:** para testes rápidos de rascunho antes da entrega final, peça ao agente uma prévia em 30 fps sem supersampling de 240 fps, e só depois rode o render final em 60 fps com motion blur temporal.

## 📚 Referências & Inspiração

- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- [FFmpeg Filters Documentation (ebur128)](https://ffmpeg.org/ffmpeg-filters.html)
