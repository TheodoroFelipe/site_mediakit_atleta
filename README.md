# 🏊‍♂️ Mídia Kit Digital - Felipe Theodoro Guimaraes

Este repositório contém o código-fonte do Mídia Kit digital do atleta master de natação **Felipe Theodoro Guimaraes** (Foz do Iguaçu - PR). 

O site foi projetado com uma estética inspirada no **padrão Olímpico** (alta performance, minimalismo e contraste de cores oficiais) com o objetivo exclusivo de **atrair, captar e converter patrocinadores** locais e nacionais.

## 🚀 Funcionalidades e Estrutura

O site é composto por uma única página responsiva (funciona em celulares e computadores), dividida nas seguintes seções de negócio:

* **Menu Fixo (Navbar):** Navegação com rolagem suave (Smooth Scroll) para acesso rápido.
* **Hero (Topo):** Header cinematográfico com arte de medalha personalizada no fundo (`felipe_header.jpg`).
* **A História:** Biografia direta, destacando o perfil do atleta (adulto, focado, público comprador).
* **Galeria (Em Ação):** Grid inteligente que recorta fotos automaticamente em formato quadrado (1:1) para um visual de "revista".
* **Resultados Oficiais:** Tabela minimalista com os principais pódios e tempos nas competições.
* **A Audiência:** Painel de conversão mostrando o alcance digital e o público do Instagram.
* **Retorno ao Patrocinador:** Cardápio de contrapartidas comerciais (visibilidade física, digital, mídia e RP).
* **Contato:** Área de conversão (CTA) com links diretos para WhatsApp, E-mail, Instagram e Facebook.

## 🛠️ Tecnologias Utilizadas

* **HTML5** (Semântico e estruturado)
* **CSS3** (Estilização nativa utilizando Flexbox, CSS Grid e variáveis globais)
* **Fontes:** *Montserrat* (para títulos imponentes) e *Open Sans* (para leitura clara), ambas via Google Fonts.
* *Nenhum framework externo (como Bootstrap ou Tailwind) foi utilizado, garantindo que o site seja extremamente leve e carregue quase instantaneamente.*

## 📸 Configuração de Imagens (Guia Rápido)

Para que o site funcione perfeitamente sem que você precise alterar nenhuma linha de código, basta colocar as suas imagens na mesma pasta do arquivo `index.html` com os **nomes exatos** descritos abaixo:

| Onde aparece no site | Nome que o arquivo deve ter | Formato sugerido |
| :--- | :--- | :--- |
| **Plano de Fundo (Topo)** | `felipe_header.jpg` | Horizontal (Arte da Medalha) |
| **Ao lado da História** | `sua-foto-perfil-aqui.jpg` | Vertical (Retrato em boa qualidade) |
| **Galeria (Foto 1)** | `foto-galeria-1.jpg` | Livre (Será cortada em quadrado pelo código) |
| **Galeria (Foto 2)** | `foto-galeria-2.jpg` | Livre (Será cortada em quadrado pelo código) |
| **Galeria (Foto 3)** | `foto-galeria-3.jpg` | Livre (Será cortada em quadrado pelo código) |

*(Nota: O formato dos arquivos de imagem deve ser sempre `.jpg` ou `.jpeg`).*

## 🌐 Como Publicar na Internet (Deploy via Vercel)

1. Crie uma pasta no seu computador (ex: `site-felipe-midikit`).
2. Coloque dentro dessa pasta o arquivo `index.html` e todas as fotos listadas na etapa anterior.
3. Acesse o [Vercel](https://vercel.com/) e crie uma conta gratuita (você pode usar seu GitHub ou e-mail).
4. No painel inicial do Vercel, clique no botão para adicionar um novo projeto.
5. Faça o upload manual da pasta que você criou.
6. O Vercel fará a leitura e criará um link público, profissional e seguro (com HTTPS) para você enviar para as marcas!

---
*Site estruturado como ferramenta comercial para captação de recursos no esporte de alta performance.*
