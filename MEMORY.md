# Memória do Projeto — LP-FDRJ

## Contexto
**Data de início:** 01/12/2026
**Projeto:** Landing Page para Majtec Serviços (fechaduras digitais)
**Marca:** Majtec Serviços
**Site atual:** https://fechaduradigitalrj.com.br (blog WordPress — marca complementar)
**Objetivo:** Substituir/Complementar o blog com landing page de alta conversão para serviços de fechaduras digitais

## Decisões Técnicas
- [x] **Stack**: HTML + Tailwind via CDN (sem build) → GitHub Pages
- [x] **Leads**: WhatsApp direto (wa.me/5521982531417)
- [x] **Paleta de cores refinada**: Azul profissional #0d2d5e / #1e40af + verde confiança #059669 / #22c55e
- [x] **Tipografia moderna**: Inter (UI) + Outfit (Headings) via Google Fonts
- [x] **Ícones**: Lucide (CDN)
- [x] **Imagens**: Otimizadas (WebP), hospedadas no repo GitHub

## LP Atual (fdrj.majtecservicos.com.br) — Análise

### Estrutura Existente (Manter)
1. **Hero**: Headline + sub + CTA WhatsApp + ilustração SVG profissional
2. **Benefícios** (6 cards grid 2-col): Atendimento RJ, instalação limpa, profissionais qualificados, personalizado, suporte pós, parceiros oficiais
3. **Prova Social**: **5 fotos instalações** (grid 5 cols desktop) + 5 depoimentos carousel
4. **Como Funciona** (8 passos numerados): Fotos/perguntas → escolha → agendamento → instalação → limpeza → configuração → ensinamento → NF+garantia
5. **Diferenciais** (6 cards): Rápido/humanizado, pagamento facilitado (Pix/cartão/parcelado), suporte pós, certificados, parceiros, NF+garantia **6m**
6. **FAQ** (5 itens): Portas antigas, vendem fechaduras, sem energia, área atendimento, tempo instalação
7. **CTA Final**: Headline + WhatsApp
8. **Footer**: CNPJ, telefone, WhatsApp float fixo

### Design Atual (CSS)
- Cores: Azul puro #0000ff (header/footer), Verde #28a745 (CTAs), Azul #0d6efd (títulos seção)
- Tipografia: Arial/sans-serif
- Grid: 2-col (≥768px) → 1-col (mobile)
- Cards: #f9f9f9 bg, shadow suave, border-radius 10px
- WhatsApp float: #25d366, 60px, fixed bottom-right

### Pontos de Melhoria (Design, mantendo estrutura)
| Área | Atual | Proposta |
|------|-------|----------|
| **Paleta** | Azul puro #0000ff (duro) | Azul profissional #0d2d5e / #1e40af + verde confiança #059669 |
| **Tipografia** | Arial (genérica) | **Inter** ou **Outfit** (Google Fonts) — moderna, legível, variável |
| **Escala tipográfica** | Pouca hierarquia | Clamp fluida: h1 clamp(2.5rem, 5vw, 3.5rem), h2 clamp(1.75rem, 3vw, 2.25rem) |
| **Espaçamento** | Fixo (40px/20px) | Scale 4/8/12/16/24/32/48/64 (Tailwind) + rhythm vertical consistente |
| **Cards** | Estáticos, sem hover | Hover: elevação + sombra colorida; ícones Lucide em vez de emojis |
| **Badges marcas** | Texto "Yale, Elsys..." | Logos oficiais SVG (cinza → colorido no hover) |
| **Depoimentos** | 5 fotos pequenas + texto | Carousel responsivo (1 mobile, 2 tablet, 3 desktop) + avatar + estrelas |
| **Fotos instalações** | 5 thumbs blogspot | Grid masonry lightbox (click → ampliar) |
| **WhatsApp float** | Cobre conteúdo mobile | Bottom bar mobile (sticky) + float desktop; aria-label |
| **Acessibilidade** | Contraste azul/branco borderline | WCAG AA: ratios ≥4.5:1; focus-visible rings; skip link |
| **Performance** | Blogger + JS + imagens não otimizadas | HTML estático, imagens WebP/AVIF, preload hero, lazy-load abaixo do fold |
| **SEO** | Meta básica | JSON-LD LocalBusiness + Service + Review + FAQPage; sitemap.xml; robots.txt |

## Conteúdo Confirmado

### Serviços Prioritários (maior valor/margem)
1. **Fechaduras digitais** (instalação, configuração, **troca de segredo**)
2. **Aquecedores de passagem a gás** (instalação, manutenção, reparo - ABNT NBR 13103)
3. **Fogões e cooktops** (instalação, conversão gás, reparo)
4. **Elétrica residencial** (quadros, tomadas, iluminação, aterramento)
5. **Suportes TV** (fixação, passagem de cabos, organização)
6. **Painéis/racks** (complementar)

> **Nota:** Majtec **não realiza manutenção** de fechaduras digitais — apenas instalação, configuração e troca de segredo.

### Marcas Certificadas (badges de autoridade)
- Intelbras
- Elsys
- Papaiz
- Yale
- Primebras
- Kuanttum
- Ezviz

### Área de Atendimento (Grande Rio)
- Rio de Janeiro (capital)
- Niterói
- Duque de Caxias
- São João de Meriti
- Belford Roxo
- Nilópolis
- Mesquita
- Nova Iguaçu
- Seropédica
- Itaguaí

### Garantias
- 3 meses mão de obra (com Nota Fiscal)
- **6 meses** se fechadura vendida/faturada pela Majtec
- Extensões via credenciamento fabricantes

### Contato Comercial
- WhatsApp Business: mesmo número da Majtec Serviços
- Atendimento formal: "Sr./Sra."
- Pagamentos: Pix, Dinheiro, Cartão, Mercado Pago
- Horário: Comercial (definir)

## Histórico
- **01/12/2026**: Projeto iniciado. CLAUDE.md e MEMORY.md criados.
- **01/12/2026**: LP atual analisada (fdrj.majtecservicos.com.br — Blogger). Estrutura, conteúdo e CSS documentados. Stack definida: HTML + Tailwind CDN → GitHub Pages; Leads via WhatsApp direto.
- **08/12/2026**: Assets reais integrados — 6 fotos de instalações convertidas para WebP (thumbs 400x400 + full ≤1000px, todos <100KB), logo Majtec convertida para favicons (16/32/48/180px), og-image (1200x630), hero illustration SVG profissional, site.webmanifest atualizado. HTML atualizado para referenciar WebP. Deploy.yml corrigido (branch master). Sitemap.xml atualizado (2026-12-08).
- **08/12/2026 (ajustes)**: 
  - Hero illustration: **foto real da entrada** (EntradafechaduraDigitalMajtecServicos.png → WebP 800px, 41.7 KB) substituindo SVG
  - **Removida 6ª foto** do grid Instalações Reais (mantidas 5 fotos)
  - **Todas as referências a 12 meses → 6 meses** (meta description, JSON-LD, Hero stats, Como Funciona, Diferenciais, FAQ)
  - **Removido FAQ** "Fazem manutenção?" (Majtec não faz manutenção, só instalação)
  - Texto "Suporte Pós-Instalação" ajustado: "manutenção" → "orientação"
  - JSON-LD FAQPage sincronizado (5 perguntas)
- **08/12/2026 (analytics & ads)**:
  - **GA4** (G-9S7NT55ZN8) + **Meta Pixel** (1332948245019089) integrados
  - **Google Ads** (AW-11471155723) com conversão `phone_call` disparada em cliques WhatsApp
  - **Consent Mode v2** (gtag consent default denied para analytics_storage, ad_storage, ad_user_data)
- **08/12/2026 (LGPD)**:
  - **Cookie Consent Banner** granular: Essenciais (sempre), Analytics (GA4), Marketing (Google Ads + Meta)
  - Banner com Accept/Reject/Customize + localStorage persistência + botão flutuante reabrir
  - Sincronizado com Consent Mode v2 (updateConsent ao aceitar/rejeitar)
- **08/12/2026 (páginas legais)**:
  - Criado `politica-privacidade.html` (LGPD completa: controlador, finalidades, bases legais, direitos Art. 18, retenção, cookies, segurança, transferência internacional, contato DPO)
  - Criado `termos-uso.html` (aceitação, uso permitido, propriedade intelectual, isenção, limitação responsabilidade, links terceiros, garantia serviços, privacidade, alterações, lei/foro)
  - Links adicionados no Footer e no Cookie Banner

## Próximos Passos
1. [x] Definir stack tecnológica (HTML + Tailwind CDN, GitHub Pages, WhatsApp direto)
2. [x] Definir paleta de cores refinada + tipografia (Inter/Outfit)
3. [x] Criar `index.html` base com Tailwind CDN + Google Fonts + Lucide icons
4. [x] Implementar seções na ordem: Hero → Benefícios → Prova Social → Como Funciona → Diferenciais → FAQ → CTA Final → Footer
5. [x] Adicionar JSON-LD (LocalBusiness, Service, Review, FAQPage)
6. [x] Criar assets placeholder (logos marcas, thumbs instalações, favicons, manifest)
7. [x] Criar robots.txt, sitemap.xml, GitHub Actions deploy.yml
8. [x] **Integrar assets reais** (fotos instalações WebP, logo Majtec favicons/og-image, hero illustration)
9. [x] **Analytics & Ads**: GA4 + Meta Pixel + Google Ads (conversão WhatsApp) + Consent Mode v2
10. [x] **LGPD**: Cookie Consent Banner granular + Consent Mode v2 sincronizado
11. [x] **Páginas legais**: `politica-privacidade.html` + `termos-uso.html`
12. [ ] Testes: Lighthouse, validação HTML (W3C), responsivo (320/768/1024/1440), acessibilidade (axe-core/WAVE)
13. [ ] Deploy GitHub Pages + domínio customizado (fdrj.majtecservicos.com.br)
14. [ ] Configurar Google Search Console + Google Meu Negócio
15. [ ] Validar JSON-LD no Rich Results Test

## Riscos / Pontos de Atenção
- Não confundir com projeto MagiServe (CRM/ERP) - este é apenas landing page
- Manter consistência com marca Majtec Serviços
- Blog WordPress existente em fechaduradigitalrj.com.br - decidir se substitui ou complementa
- SEO local é crítico (Google Meu Negócio, schema LocalBusiness)
- WhatsApp é canal principal de conversão - CTA deve ser proeminente