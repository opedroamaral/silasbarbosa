# Design Spec — silasbarbosadias.org Redesign

## Entendimento

- **Projeto:** Redesign visual + refinamento de copy do site do Dr. Silas Barbosa Dias
- **Público:** Dois perfis — leigos (espiritualidade/desenvolvimento pessoal) e profissionais (formação em Psicanálise Teoterapêutica)
- **Objetivo:** Apresentar quem é o Dr. Silas + exibir formações e produtos de forma clara
- **Abordagem:** Manter estrutura das seções atuais; refinar textos para maior impacto
- **Stack:** HTML + CSS + JS puro — deploy GitHub + Vercel

---

## 📋 Decision Log

| Decisão | Alternativas | Motivo |
|---|---|---|
| Direção visual: "O Santuário" híbrido | A (claro), C (foco no Silas) | Logo carmesim/escura pede fundo escuro; seções internas claras para leitura |
| Hero escuro, seções internas claras | Tudo escuro / tudo claro | Contraste e legibilidade para textos longos |
| Identidade tipográfica para logo | Refazer logo | Logo existente (cruz+montanha carmesim) será usada como imagem |
| HTML/CSS/JS estático + Vercel | Wix/Webflow/WordPress | Controle total, velocidade, custo zero de hospedagem |

---

## 🎨 Sistema Visual

### Paleta
| Token | Hex | Uso |
|---|---|---|
| `--bg-dark` | `#0f0e0d` | Hero, navbar, footer |
| `--bg-light` | `#f5f0e8` | Seções de conteúdo (creme) |
| `--text-dark` | `#e8e0d0` | Texto sobre fundo escuro |
| `--text-light` | `#1a1714` | Texto sobre fundo claro |
| `--accent` | `#9b2c2c` | Carmesim — cor da logo, CTAs, destaques |
| `--accent-gold` | `#c9a84c` | Dourado-envelhecido — ornamentos sutis |
| `--border` | `rgba(201,168,76,0.2)` | Divisores, bordas finas |

### Tipografia
| Papel | Fonte | Peso |
|---|---|---|
| Headings | Playfair Display (Google Fonts) | 400, 700 |
| Body | Lora | 400, 400i |
| UI / Labels | Inter | 400, 500 |

### Layout
- Max-width: `1100px`, centralizado
- Espaçamento generoso — muito "ar" entre seções
- Ornamentos: linhas finas douradas, citações em destaque com recuo lateral

---

## 📐 Estrutura de Seções

1. **Navbar** — logo + navegação âncora discreta
2. **Hero** — fundo escuro, frase + subtítulo + CTA duplo
3. **Quem é o Dr. Silas** — foto + bio + frase-filosofia
4. **Por que Teoterapia?** — texto pessoal refinado + 3 pilares em cards
5. **Formações e Produtos** — grid de ofertas (cursos + assinatura)
6. **Planos de Assinatura** — tabela Básico vs Premium com CTA
7. **Formação Profissional** — destaque para Psicanálise Teoterapêutica
8. **Citação âncora** — a frase do Silas em destaque pleno
9. **Footer** — contato + redes sociais

---

## ⬜ Aberto / Pendente

- [ ] Foto do Dr. Silas para o hero/bio
- [ ] Confirmar textos refinados seção a seção
- [ ] Confirmar se há mais produtos além dos listados no site atual
