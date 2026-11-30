# Portfólio — Leonardo Fin Rodrigues

Portfólio pessoal estático feito com **HTML5, CSS3 e JavaScript puro**, publicado no GitHub Pages:
**https://leofr007.github.io/**

Não usa backend, frameworks, bibliotecas, npm nem etapa de build.

```
.
├── index.html                       # Estrutura e todo o conteúdo textual
├── style.css                        # Estilos (variáveis de cor, tipografia e espaçamento em :root)
├── script.js                        # Menu, dados configuráveis (CONFIG), GitHub e animações
├── assets/
│   ├── favicon.svg                  # Ícone do site
│   ├── og-image.png                 # Imagem de compartilhamento (LinkedIn, WhatsApp...)
│   ├── curriculo-leonardo-fin-rodrigues.pdf   # Currículo público (sem telefone e sem foto)
│   └── projetos/war-interface.webp  # Captura de tela do jogo WAR
└── README.md
```

## Visualizar localmente

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Onde alterar o conteúdo

| O quê | Onde |
|---|---|
| Textos (hero, sobre, habilidades, projetos, formação) | `index.html` |
| Título, descrição e Open Graph (SEO) | `<head>` do `index.html` |
| Foto, currículo, LinkedIn, e-mail, WhatsApp, GitHub | bloco `CONFIG` no topo do `script.js` |
| Links de comprovação das certificações | `CONFIG.certificationLinks` |
| Datas dos marcos da formação | `CONFIG.milestones` (falta o ano de ingresso na PUCRS) |
| Cores e fontes | variáveis em `:root` no `style.css` |

Campos vazios (`''`) no `CONFIG` são tratados como "não informado" e não aparecem na página.

## Projetos

Os projetos em destaque são cards `<article class="project-case">` em `index.html`, na ordem de relevância.
Para adicionar um projeto, copie um card inteiro e ajuste:

- selos (`project-meta`), título, resumo, **Problema** e **O que eu desenvolvi**;
- **Principais funcionalidades** (`check-list`) e o bloco recolhível **Arquitetura e desafios técnicos**;
- tecnologias e o botão **Ver repositório** (e, se houver, um segundo botão para a demonstração).

Imagem real: coloque em `assets/projetos/` (prefira `.webp` com até ~1000 px de largura) e use
`<img src="assets/projetos/arquivo.webp" alt="Descrição" width="960" height="573" loading="lazy">`.
Com captura de tela, adicione a classe `project-case--wide` ao card para a imagem ocupar a largura toda.

## Seção "Mais no GitHub"

Lista automaticamente os outros repositórios públicos, usando a API pública do GitHub (sem token):

```js
github: {
  username: 'LeoFR007',
  featured: [],                                   // lista manual (tem prioridade)
  autoSelect: true,
  exclude: ['PUGCS', 'war', 'Cubo_Magico_C', 'aluguel'], // já em destaque ou fora do perfil técnico
  limit: 6,
  cacheMinutes: 60,
},
```

Ao criar um card para um repositório novo, acrescente o nome dele em `exclude` para não aparecer duas vezes.
A resposta da API fica em cache no `localStorage`; se a API falhar, o link para o perfil continua visível.

## Currículo

O botão "Baixar currículo (PDF)" usa `CONFIG.resume`. O PDF publicado é uma **versão pública**:
sem telefone, sem foto e sem dados pendentes. Para atualizar, substitua o arquivo em `assets/`
mantendo o mesmo nome. Nunca publique CPF, RG, endereço ou data de nascimento.

## Foto

Coloque a foto em `assets/` (sem acentos ou espaços no nome) e preencha `CONFIG.photo`:

```js
photo: { src: 'assets/foto.jpg', width: 600, height: 600 },
```

Sem foto, o hero mostra um espaço reservado neutro.

## Publicar

O site é publicado pelo GitHub Pages a partir da branch `main`, pasta raiz:

```bash
git add . && git commit -m "Descreva a mudança" && git push
```

Em 1 a 2 minutos a mudança aparece em https://leofr007.github.io/.

## Acessibilidade, desempenho e SEO

- HTML semântico, um único `h1`, link "Pular para o conteúdo", foco visível e alvos de toque ≥ 44 px.
- Menu móvel com `aria-expanded`, fechamento por `Esc` e ao tocar fora.
- Sem JavaScript, o menu fica visível e todo o conteúdo textual permanece acessível.
- Animações só de `opacity`/`translate`, desligadas com `prefers-reduced-motion`.
- Fontes do sistema, ícones SVG inline, imagem de projeto com lazy loading e dimensões declaradas.
- Dados da API inseridos com `textContent`, nunca com `innerHTML`.
- SEO: título e descrição dedicados, URL canônica, Open Graph com imagem 1200×630 e dados estruturados `schema.org/Person`.
