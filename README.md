# 💻 Portfolio Website - Modern & Dark Theme

Um website de **Portfólio Pessoal** moderno, responsivo e de alto impacto visual. O design adota uma paleta de cores minimalista escura (*Dark Mode*) com realces vibrantes em vermelho, utilizando recursos avançados de animação puramente através de CSS para criar micro-interações envolventes para o usuário.

---

## 🚀 Tecnologias e Conceitos Aplicados

* **HTML5 Semântico:** Estruturação organizada utilizando a tag `<header>` para a barra de navegação fixa, `<nav>` para os links de ancoragem institucional e `<section>` para segmentar a área de apresentação principal (*Hero Section*).
* **CSS3 Avançado & Efeitos Visuais:**
  * **Efeito de Digitação Dinâmico (Typing Effect):** Implementação de animações complexas via `@keyframes words` e `@keyframes cursor` aplicadas a pseudo-elementos (`::before` e `::after`). Isso simula um texto sendo digitado e apagado de forma automática sem a necessidade de scripts JavaScript.
  * **Efeitos de Brilho Neon (Glow Effects):** Aplicação refinada da propriedade `box-shadow: 0 0 25px #b74b4b;` na imagem de exibição e nos elementos interativos ao passar o mouse (*hover*).
  * **Unidades de Medida Relativas (UI/UX):** Uso estratégico de `rem` para tipografia e espaçamentos, permitindo melhor controle de escala global através da redefinição do tamanho base do documento (`html { font-size: 62.5%; }`).
  * **Transições Fluídas:** Uso de `transition` combinado com transformações geométricas (`transform: scale() translateY()`) para criar elevações dinâmicas nos cartões de redes sociais e botões.
* **Design Responsivo (Mobile First & Breakpoints):**
  * Uso de **Media Queries** (`@media`) para adaptar o layout flexível a resoluções menores de 1000px e 995px.
  * Reconfiguração do fluxo direcional da seção principal (`flex-direction: column`) para garantir legibilidade perfeita em tablets e smartphones.
* **Ecossistemas Externos:**
  * Integração com a biblioteca de vetores **Font Awesome v6.5.2** via CDN para exibição dos ícones de redes sociais (LinkedIn, GitHub, X/Twitter, Instagram).
  * Importação e renderização da família tipográfica **Poppins** diretamente do catálogo Google Fonts.

---

## 🛠️ Estrutura de Navegação do Projeto

O site já vem com a arquitetura pronta para as seguintes seções:
* **Home:** Apresentação de perfil com imagem estilizada e texto animado.
* **Services / Skills:** Módulos para listagem de capacidades técnicas.
* **Education / Experience:** Linhas do tempo para trajetória acadêmica e profissional.
* **Contact:** Área destinada a canais de comunicação do desenvolvedor.

---

Desenvolvido com dedicação e foco no crescimento profissional.

Giovanna Pizon

Desenvolvedora Frontend
