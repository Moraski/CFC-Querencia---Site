# Site do CFC Querência

Site oficial da **Autoescola CFC Querência**, em Querência-MT. Está no ar e é usado no dia a dia da autoescola para atrair alunos pelo Google e levar o contato direto para o WhatsApp.

🌐 **No ar:** [cfcquerencia.com](https://cfcquerencia.com)

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

---

## O problema

A autoescola recebia quase todos os pedidos de orçamento pelo WhatsApp, e cada atendimento começava do zero: quais planos existem, quanto custa, o que está incluído, como funciona o processo. O site precisava responder essas perguntas e aparecer para quem pesquisa autoescola em Querência no Google.

## O que o site faz

- **Planos de primeira habilitação** (moto + carro, só carro e só moto), com o preço "a partir de" de cada categoria e o que cada plano inclui
- **Orçamento interativo:** a pessoa escolhe a categoria e quantas aulas quer, e o site abre o WhatsApp com a mensagem pronta
- **Uma página por serviço**, pensada para quem procura no Google: primeira habilitação, CNH de moto, CNH de carro, adição de categoria e renovação de CNH
- **Passo a passo do processo**, dúvidas frequentes, avaliações de alunos, fotos da estrutura e contato
- **Botão fixo de WhatsApp** em todas as páginas

## Tecnologias e por que cada uma

| Tecnologia | Por que foi escolhida |
| --- | --- |
| **Astro** | Gera páginas HTML prontas. O Google lê tudo na hora e o site abre rápido até no 4G |
| **Ilhas de React** | Só o orçamento interativo usa React, e ele só é baixado quando aparece na tela. O resto do site não carrega JavaScript |
| **TypeScript** | Os dados (planos, preços, páginas) têm tipos. Um campo esquecido ou um texto no lugar de número trava o `npm run build` antes de ir para o ar |
| **Tailwind CSS** | As cores da marca ficam num lugar só (`global.css`); trocou ali, muda o site inteiro |
| **Vercel** | Cada `git push` na `main` publica uma versão nova automaticamente |

## SEO local

- Título e descrição de cada página falando "Querência-MT", do jeito que as pessoas pesquisam
- Bloco JSON-LD dizendo ao Google que o site é de uma autoescola (`DrivingSchool`), com endereço e horário
- Perguntas frequentes marcadas para aparecerem direto no resultado da busca
- Sitemap gerado sozinho, imagem de compartilhamento (Open Graph) e redirecionamentos das páginas antigas

## Conteúdo separado do código

Quem cuida do site não precisa mexer em componente nenhum para atualizar informação. Tudo fica em `src/data/`:

| Arquivo | O que tem |
| --- | --- |
| `site.ts` | Telefone, WhatsApp, endereço, horários |
| `pacotes.ts` | Planos e preços reais, conferidos com o CFC em 29/10/2026 |
| `paginas.ts` | Páginas de serviço; cada item vira uma página nova |
| `faq.ts` | Perguntas frequentes |
| `avaliacoes.ts` | Avaliações de alunos |
| `servicos.ts` | Passos do processo e diferenciais |

Para mudar um preço, basta editar `pacotes.ts`. Para criar uma página de serviço, basta copiar um item de `paginas.ts`.

## Estrutura

```
src/
├── data/         conteúdo editável (veja a tabela acima)
├── components/   uma seção da página por arquivo (Hero, Pacotes, Orcamento, Duvidas...)
├── layouts/      Base.astro: <head>, SEO, menu e rodapé
├── lib/          whatsapp.ts: monta o link do WhatsApp com a mensagem
├── pages/        index, páginas de serviço ([servico].astro) e 404
├── assets/       fotos e logo
└── styles/       global.css: cores, fontes e botões
public/           favicon, imagem de compartilhamento, robots.txt
```

## Como rodar

Requer [Node.js](https://nodejs.org) 24 (LTS).

```bash
npm install      # instala as dependências
npm run dev      # abre em http://localhost:4321 e atualiza ao salvar
npm run build    # confere os tipos e gera o site final em dist/
npm run preview  # mostra o site final, igual ao que vai para o ar
```

## Próximos passos

- Orçamento que mostra o valor do plano escolhido e o custo total estimado com taxas e exames
- Testes automáticos dos dados de preços no GitHub Actions

---

Feito por [Felipe Moraski](https://github.com/Moraski).
