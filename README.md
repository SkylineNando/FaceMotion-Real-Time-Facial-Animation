# FaceMotion — Real-Time Facial Animation

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-009688?style=for-the-badge&logo=google&logoColor=white)

## 📖 Sobre o projeto

O **FaceMotion** é uma aplicação web experimental de animação facial em tempo real que permite transformar fotografias estáticas em retratos interativos, utilizando os movimentos faciais capturados pela webcam do usuário.

O sistema utiliza visão computacional, geometria tridimensional, processamento de imagens e técnicas de deformação facial para reproduzir expressões humanas diretamente em uma fotografia.

Todo o processamento facial acontece no navegador, sem necessidade de backend, banco de dados ou chaves de API.

## 🚀 Funcionalidades

- Rastreamento facial em tempo real.
- Mapeamento da malha de 468 pontos faciais.
- Animação de fotografias estáticas.
- Renderização tridimensional utilizando WebGL.
- Renderização alternativa em Canvas 2D.
- Detecção de abertura da boca.
- Detecção de sorriso.
- Reprodução de piscadas.
- Movimento das sobrancelhas.
- Rotação horizontal e vertical da cabeça.
- Detecção de inclinação lateral da cabeça.
- Calibração automática da expressão neutra.
- Calibração manual.
- Controle de intensidade dos movimentos.
- Controle de suavização das expressões.
- Controles manuais independentes da webcam.
- Modo de demonstração automática.
- Exportação de imagens em PNG.
- Upload de fotografias.
- Suporte a Drag and Drop.
- Interface responsiva.
- Modo claro e escuro automático.
- Processamento facial local.

## 🧠 Como funciona

A aplicação captura os movimentos faciais do usuário através da webcam e utiliza o MediaPipe Face Mesh para identificar pontos de referência do rosto.

As coordenadas detectadas são analisadas matematicamente para identificar expressões, movimentos e alterações na geometria facial.

Essas informações são convertidas em parâmetros de animação e aplicadas à fotografia selecionada.

### Fluxo de processamento

```text
Webcam
   │
   ▼
MediaPipe Face Mesh
   │
   ▼
Mapeamento facial
   │
   ▼
Extração de expressões
   │
   ▼
Calibração e normalização
   │
   ▼
Suavização dos movimentos
   │
   ▼
Motor de animação
   │
   ├── WebGL 3D
   └── Canvas 2D
   │
   ▼
Fotografia animada
```

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Interface e responsividade |
| JavaScript | Processamento e lógica |
| MediaPipe Face Mesh | Rastreamento facial |
| MediaPipe Camera Utils | Gerenciamento da câmera |
| MediaPipe Drawing Utils | Visualização da malha facial |
| WebGL | Renderização tridimensional |
| Canvas API | Renderização bidimensional |
| WebRTC / MediaDevices | Captura da webcam |
| FileReader API | Carregamento de fotografias |
| RequestAnimationFrame | Ciclo de renderização |
| GLSL | Shaders gráficos |

## ⚙️ Especificações técnicas

| Característica | Configuração |
|---|---|
| Malha facial principal | 468 vértices |
| Rastreamento simultâneo | 1 rosto |
| Resolução solicitada da webcam | 1280 × 720 |
| Resolução da imagem renderizada | 720 × 720 |
| Confiança mínima de detecção | 60% |
| Confiança mínima de rastreamento | 70% |
| Calibração inicial | 20 quadros |
| Intensidade ajustável | 20% a 220% |
| Suavização ajustável | 0% a 90% |
| Formato de exportação | PNG |
| Backend | Não necessário |
| Banco de dados | Não necessário |
| Microfone | Não utilizado |

## 🎭 Expressões faciais

O motor de animação utiliza sete parâmetros principais:

| Parâmetro | Descrição |
|---|---|
| Yaw | Rotação horizontal da cabeça |
| Pitch | Rotação vertical da cabeça |
| Roll | Inclinação lateral da cabeça |
| Mouth | Abertura da boca |
| Smile | Intensidade do sorriso |
| Blink | Fechamento dos olhos |
| Brow | Elevação das sobrancelhas |

Os parâmetros são normalizados e suavizados antes de serem aplicados ao sistema de renderização.

## 🧊 Motor de renderização 3D

O sistema utiliza WebGL para construir uma representação geométrica do rosto a partir dos pontos detectados na fotografia.

O motor implementa:

- Malha facial triangulada.
- Mapeamento de texturas UV.
- Vertex Shaders.
- Fragment Shaders.
- Transformações tridimensionais.
- Projeção em perspectiva.
- Rotação nos três eixos.
- Deformação dinâmica dos vértices.
- Anéis geométricos para suavizar a movimentação das regiões externas do rosto.
- Interpolação dos movimentos faciais.
- Abertura artificial da cavidade bucal.
- Deformação das pálpebras e sobrancelhas.

Quando o modo tridimensional não está disponível, o sistema utiliza um motor alternativo baseado em Canvas 2D.

## 📂 Estrutura do projeto

```text
FaceMotion/
│
├── index.html
└── README.md
```

A aplicação possui uma arquitetura compacta, concentrando HTML, CSS e JavaScript em um único arquivo.

Não é necessário instalar frameworks, compiladores, gerenciadores de pacotes ou dependências locais.

## 💻 Instalação

### Requisitos

- Navegador moderno.
- Suporte a JavaScript.
- Suporte a Canvas API.
- Suporte a WebGL para o modo 3D.
- Webcam para rastreamento facial.
- Conexão com a internet para carregar as bibliotecas externas.

### Executando localmente

Salve o código-fonte como `index.html`.

Caso tenha Python instalado, abra o terminal na pasta do projeto e execute:

```bash
python -m http.server 8000
```

Acesse:

```text
http://localhost:8000
```

Também é possível utilizar o Live Server do Visual Studio Code.

### Publicação em servidor web

O projeto pode ser hospedado em:

- GitHub Pages.
- Netlify.
- Vercel.
- Cloudflare Pages.
- HostGator.
- Servidores Apache ou Nginx.

Em ambientes públicos, utilize HTTPS para permitir o acesso seguro à webcam.

## 📷 Como utilizar

1. Abra a aplicação no navegador.
2. Envie uma fotografia ou utilize o retrato de exemplo.
3. Clique em **Ligar webcam**.
4. Autorize o acesso à câmera.
5. Mantenha o rosto relaxado durante a calibração.
6. Movimente a cabeça e faça expressões faciais.
7. Ajuste a intensidade e a suavização.
8. Utilize o modo 3D quando disponível.
9. Capture o resultado em PNG.

Também é possível testar a aplicação sem webcam através do modo de demonstração ou dos controles manuais.

## 🔐 Segurança e privacidade

O FaceMotion foi desenvolvido com uma arquitetura de processamento facial local.

- O código da aplicação não envia fotografias para um servidor de processamento.
- Os quadros da webcam são processados no navegador.
- Não é necessário criar uma conta.
- Não são utilizadas chaves de API.
- Não existe banco de dados para armazenamento facial.
- O usuário pode interromper a captura da webcam.
- A aplicação não solicita acesso ao microfone.

As bibliotecas do MediaPipe são carregadas através de CDN, e as fontes são obtidas pelo Google Fonts. Portanto, existem conexões externas para carregamento desses recursos.

Utilize somente fotografias próprias ou imagens de pessoas que tenham autorizado sua utilização.

## ⚠️ Limitações

Este projeto utiliza técnicas de deformação geométrica e não um modelo generativo completo de vídeo.

Por esse motivo:

- Fotografias frontais apresentam melhores resultados.
- Movimentos extremos podem gerar distorções.
- Regiões ocultas do rosto não são reconstruídas realisticamente.
- O desempenho depende do hardware e do navegador.
- Óculos escuros e obstruções faciais podem reduzir a precisão.
- A exportação atual é limitada a imagens PNG.
- O modo tridimensional depende da detecção facial e da disponibilidade do WebGL.

## 🗺️ Roadmap

Possíveis funcionalidades para versões futuras:

- [ ] Gravação de vídeo em WebM.
- [ ] Exportação de animações em GIF.
- [ ] Exportação de vídeo em MP4.
- [ ] Sincronização labial com áudio.
- [ ] Rastreamento individual dos olhos.
- [ ] Controle independente das sobrancelhas.
- [ ] Reconstrução facial tridimensional avançada.
- [ ] Melhoria da movimentação dos cabelos.
- [ ] Suporte a múltiplos rostos.
- [ ] Processamento otimizado para dispositivos móveis.
- [ ] Funcionamento totalmente offline.
- [ ] Aplicação instalável como PWA.
- [ ] Integração com OBS Studio.
- [ ] Suporte a avatares virtuais.
- [ ] Suporte a WebGPU.

## 🌎 Possíveis aplicações

- Criação de avatares digitais.
- Produção de conteúdo interativo.
- Entretenimento digital.
- Animação de personagens.
- Experimentação em visão computacional.
- Projetos educacionais.
- Prototipagem de interfaces humanas digitais.
- Pesquisa em animação facial.
- Desenvolvimento de personagens virtuais.

## 🤝 Contribuições

Contribuições, sugestões e melhorias são bem-vindas.

1. Faça um fork do repositório.
2. Crie uma branch para sua funcionalidade.
3. Implemente suas alterações.
4. Realize o commit.
5. Envie um Pull Request.

## 📚 Referências

- [Google MediaPipe](https://github.com/google-ai-edge/mediapipe)
- [WebGL API](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)
- [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [MediaDevices API](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices)
- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 📄 Licença

A licença deste projeto deverá ser definida pelo mantenedor do repositório.

As dependências externas permanecem sujeitas às suas respectivas licenças.

## 👨‍💻 Desenvolvedor

**Fernando Bueno**

Projeto experimental dedicado à visão computacional, computação gráfica e animação facial em tempo real.

---

**FaceMotion — Bringing static portraits to life.**

Se você gostou deste projeto, considere deixar uma ⭐ no repositório.
