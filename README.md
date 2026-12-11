# AURÉ — Hair Atelier

Site demonstrativo em React + Vite. Marca fictícia criada para este projeto.

## Abrir no VS Code
1. Extraia o ZIP e abra a pasta `aure-hair-atelier` no VS Code.
2. Instale o Node.js LTS caso ainda não tenha.
3. Abra Terminal > Novo Terminal e execute:

```sh
npm install
npm run dev
```

Abra o endereço exibido no terminal. Não abra index.html com duplo clique nem use Live Server: este projeto usa Vite.

## Publicar no GitHub e na Vercel
1. No VS Code, abra Controle do Código-Fonte > Inicializar Repositório.
2. Faça o primeiro commit e use Publicar no GitHub. Não envie node_modules.
3. Na Vercel, selecione Add New > Project e importe o repositório.
4. Framework Preset: Vite. Build Command: `npm run build`. Output Directory: `dist`.
5. Se o repositório contiver diretamente package.json, mantenha Root Directory na raiz. Se você enviar a pasta aure-hair-atelier dentro do repositório, selecione essa pasta.
6. Clique em Deploy. Os próximos pushes para a branch de produção atualizam o site.

Também é possível testar a versão de produção com `npm run build` e `npm run preview`.

## Personalizar
No início de `src/main.jsx`, edite CONFIG:
- whatsapp: telefone com país e DDD, apenas números. Exemplo de formato brasileiro: 55 + DDD + número. Não use um número que não pertença ao salão.
- instagram: URL completa do perfil.
- endereco e horario: substitua os textos demonstrativos.
- video: caminho do vídeo opcional.

O formulário abre uma conversa de WhatsApp com nome e serviço. Não há agenda, pagamento, confirmação automática nem banco de dados. Enquanto o telefone estiver vazio, o site mostra o estado de demonstração sem enviar dados.

## Vídeo cinematográfico opcional
Coloque um arquivo próprio em `public/media/abertura.mp4` e ajuste `video: '/media/abertura.mp4'` em CONFIG. Use MP4 H.264, preferencialmente até 10 MB e entre 10 e 20 segundos. O vídeo ocupa o fundo da primeira tela, reproduz em loop, inicia sem som e permite ativá-lo. Se não for configurado ou falhar, a imagem permanece. Navegadores podem limitar autoplay; o pôster continua visível. Não há arquivo de vídeo incluído.

## Imagens e fontes
As fotos de inspiração são carregadas por URLs externas do Unsplash; não representam trabalhos realizados pelo salão fictício. As fontes Cormorant Garamond e Manrope são carregadas do Google Fonts. Há fontes locais de fallback. Para produção, use fotos próprias ou licenciadas e prefira armazenar versões otimizadas em `public/media`, atualizando os caminhos em photos. O carregamento de imagens e fontes externas depende de internet e da disponibilidade dos provedores.

## Estrutura
- src/main.jsx — conteúdo, configuração, formulário e componentes.
- src/style.css — identidade visual, animações e layout responsivo.
- public/media/ — imagens e vídeo próprios.
- public/favicon.svg — ícone da marca.
- index.html — título, descrição e montagem do React.

Inclui navegação mobile, serviços expansíveis, abertura animada a cada atualização, animações de entrada, botão flutuante, foco no modal, fechamento com Escape e respeito à preferência por menos movimento.
