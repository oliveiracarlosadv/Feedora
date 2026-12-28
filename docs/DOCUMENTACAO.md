# Documentação do Feedora

[Abrir o Feedora](https://oliveiracarlosadv.github.io/Feedora/) · [Página do Feedora](https://oliveiracarlosadv.github.io/Feedora/sobre/) · [Voltar ao README](../README.md)

- [Guia de uso](#guia-de-uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Como funciona por dentro](#como-funciona-por-dentro)
- [Como alterar](#como-alterar)
- [Como hospedar](#como-hospedar)

## Guia de uso

### Texto

- Escreva a frase no campo **Texto do post**. A prévia muda enquanto você digita.
- Para negrito, selecione um trecho e toque em **Negrito**. Sem seleção, o botão age na palavra em que está o cursor. Toque de novo para desfazer.
- Você também pode escrever `*entre asteriscos*`. Os asteriscos não aparecem na imagem.
- **Justificar texto** alinha a frase nas duas margens. A última linha de cada parágrafo fica à esquerda. Toque de novo para desligar.
- **Limpar texto** apaga a frase e mantém imagem, cor e formato. O botão **Desfazer** aparece por 5 segundos.
- **Tamanho da letra** define o tamanho máximo. Se o texto não couber, a letra diminui sozinha.
- Se nem assim couber, aparece um aviso para encurtar o texto.

### Formato

Fica logo abaixo da caixa de texto.

| Formato | Tamanho em pixels |
|---|---|
| Quadrado | 1080 × 1080 |
| Retrato (feed 4:5) | 1080 × 1350 |
| Paisagem (feed 1,91:1) | 1080 × 566 |
| Story | 1080 × 1920 |

Na paisagem, a imagem anexada fica ao lado do texto.

No story, o conteúdo fica longe das bordas de cima e de baixo, onde o aplicativo costuma mostrar botões.

### Imagem anexada

- Na aba **Texto**, toque em **Anexar imagem**. Ela aparece abaixo do texto, uma por post.
- **Retangular** é uma faixa na largura do texto. **Quadrada (inteira)** mostra a foto inteira, sem cortes, no maior tamanho que couber. A moldura segue a proporção da foto: uma foto quadrada fica quadrada.
- Ajuste o zoom e a posição para enquadrar. No modo inteiro, a foto só é cortada se você aumentar o zoom.
- O tamanho se adapta ao espaço livre. Para a imagem aparecer maior, encurte o texto ou use **Retrato** ou **Story**.
- O post também pode ter só a imagem, sem texto.

### Visual

- **Cor do fundo:** 12 cores prontas, ou **Outra cor** para escolher livremente. A letra fica clara ou escura conforme o fundo.
- **Posição:** conteúdo no topo ou no centro da imagem.

### Perfil

- Escolha a foto e ajuste zoom e posição.
- Preencha nome e usuário. O `@` é colocado automaticamente.
- Ligue ou desligue o selo. Ele é só um desenho e não comprova verificação em rede social.

O perfil vale para todos os posts, inclusive os já salvos.

### Posts

Tudo é salvo automaticamente. Na aba **Posts** você cria, reabre, duplica e exclui. Após excluir, o botão **Desfazer** aparece por 5 segundos.

### Postar e salvar

- **Postar** usa o formato escolhido na aba **Texto** e abre o menu de compartilhar do celular com a imagem. Se o navegador não permitir, a imagem aparece na tela para você segurar o dedo e salvar.
- **Salvar** mostra o post em quatro tamanhos do Instagram: feed retrato, feed paisagem, story e feed quadrado. Toque em um para salvar o PNG. O formato do post aberto não muda.
- No iPhone, **Salvar** abre o menu de compartilhar: toque em **Salvar Imagem** para guardar em Fotos.

### Salvar como aplicativo

A tela de boas-vindas aparece na primeira visita. Para rever, abra **Perfil** e toque em **Salvar o Feedora no celular**.

- **iPhone:** no Safari, toque em **Compartilhar** (se não aparecer, toque antes em **•••**), depois em **Adicionar à Tela de Início** e **Adicionar**.
- **Android:** no Chrome, toque em **⋮** e em **Adicionar à tela inicial** ou **Instalar app**. Quando o navegador permite, aparece também o botão **Instalar agora**.

No iPhone, o aplicativo salvo guarda os dados separados do Safari. Salve antes de preencher o perfil. O app precisa de internet para abrir.

### Atualizações

Ao abrir o app, ou ao voltar para ele, o Feedora verifica se há versão nova no site e recarrega sozinho. Isso não mexe no perfil nem nos posts. Sem internet, a verificação é ignorada.

## Perguntas frequentes

**Preciso criar conta?** Não.

**Meus posts aparecem em outro aparelho?** Não. Eles ficam só no navegador em que foram criados.

**Perdi meus posts. Dá para recuperar?** Não, se os dados do navegador foram apagados. Navegação anônima também não guarda os posts.

**O Feedora publica sozinho no Instagram?** Não. Ele gera a imagem e abre o menu de compartilhar; você conclui a publicação na rede social.

**Minha foto é enviada para algum servidor?** Não pelo Feedora. Ela é processada no próprio navegador e só sai do aparelho quando você compartilha a imagem.

## Como funciona por dentro

O app é um único arquivo, [`index.html`](../index.html), sem dependências de JavaScript e sem etapa de build.

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `sobre/` | Página de apresentação, com o sobre e o como usar |
| `logo.svg` | Logo em vetor |
| `icone.png` e `icone-192.png` | Ícones do aplicativo |
| `manifest.webmanifest` | Dados para instalar como aplicativo |
| `docs/` | Documentação e imagens do README |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos como estão |

Principais funções do código:

| Função | O que faz |
|---|---|
| `parse` | Separa o texto em parágrafos, palavras e trechos em negrito |
| `layout` | Quebra as linhas e verifica se o texto cabe |
| `draw` | Desenha o post no `<canvas>`, que é a própria prévia e a imagem final |
| `shrink` | Reduz a foto escolhida e converte para JPEG |
| `picture` | Carrega a imagem anexada ao post |
| `write` | Salva os dados no navegador |
| `update` | Compara a data da página com a do site (`Last-Modified`) e recarrega se houver versão nova |
| `welcome` | Abre a tela de boas-vindas |
| `share` e `download` | Compartilham ou baixam o PNG |

As imagens anexadas ficam no IndexedDB (banco `feedora`), porque o `localStorage` é pequeno para fotos. O post guarda só o código da imagem, e as que não são mais usadas são apagadas quando o app abre.

Os demais dados ficam no `localStorage`, na chave `kuatiara.v1` (um nome anterior do projeto). Não mude essa chave: quem já usa o app perderia os posts salvos. A estrutura é:

```json
{
  "me": { "nome": "", "user": "", "foto": "data:image/jpeg;base64,...", "selo": true, "zoom": 1, "px": 0.5, "py": 0.3 },
  "posts": [{ "id": "", "txt": "", "bg": "#ffffff", "fmt": "sq", "pos": "top", "size": 104, "just": false, "img": "código da imagem", "shape": "ret", "iz": 1, "ix": 0.5, "iy": 0.5 }],
  "cur": "id do post aberto"
}
```

O código também tem trechos com `window.claude`, usados quando a página é aberta como artefato no Claude. Em um site comum, eles não têm efeito.

## Como alterar

| Para mudar | Edite em `index.html` |
|---|---|
| Cores prontas | `COLORS` |
| Tamanhos das imagens | `SIZES` |
| Frase e perfil iniciais | `initial` |
| Cor do selo | `BLUE` |
| Cores da interface | Variáveis em `:root`, no início do CSS |

Para testar no computador, baixe o repositório e rode na pasta dele:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Depois abra `http://127.0.0.1:8000`.

## Como hospedar

**GitHub Pages:** cada envio para a branch `main` atualiza o site em alguns minutos. Em uma cópia do repositório, ative em **Settings → Pages**, com a branch `main` e a pasta `/ (root)`.

**Outro site:** envie `index.html`, `manifest.webmanifest`, `icone.png`, `icone-192.png`, `logo.svg` e a pasta `sobre/` para o mesmo lugar. Use https, porque os navegadores só liberam o menu de compartilhar em páginas seguras.
