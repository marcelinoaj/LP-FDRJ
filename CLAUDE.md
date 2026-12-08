# Instruções do Projeto — LP-FDRJ

## Visão Geral
Landing Page para **Fechadura Digital RJ** (marca complementar da Majtec Serviços).
- Site oficial: https://fechaduradigitalrj.com.br
- Blog integrado à estratégia Majtec
- Foco: conversão de leads para serviços de fechaduras digitais

## Stack Tecnológica (DEFINIDA)
- [x] **Framework**: HTML puro (sem build step)
- [x] **Estilização**: Tailwind CSS via CDN (Play CDN)
- [x] **Hospedagem**: GitHub Pages (domínio custom: fdrj.majtecservicos.com.br)
- [x] **Leads/Contato**: WhatsApp direto (`wa.me/5521982531417`) — sem formulário/backend
- [x] **Ícones**: Lucide via CDN (`<script src="https://unpkg.com/lucide@latest">`)
- [x] **Fonte**: Inter / Outfit via Google Fonts (`<link rel="preconnect" href="https://fonts.googleapis.com">`)
- [x] **Imagens**: WebP otimizadas, lazy-loading nativo, hospedadas no repo `/assets/img/`

## Requisitos Funcionais (Baseados na LP atual — melhorar design, manter estrutura)
1. **Hero**: Headline + subheadline + CTA WhatsApp principal + badge confiança (parceiros oficiais)
2. **Benefícios** (6 cards): Atendimento RJ/Grande Rio, instalação limpa/rápida, profissionais qualificados, consultoria personalizada, suporte pós-instalação, **logos marcas parceiras** (Yale, Elsys, Papaiz, Intelbras + Primebras, Kuanttum, Ezviz)
3. **Prova Social**: 
   - Grid fotos instalações reais (lightbox ao clicar)
   - Carousel depoimentos (avatar + nome + estrelas + texto)
4. **Como Funciona** (8 passos numerados + ícones): Diagnóstico por fotos → Indicação modelo → Agendamento → Instalação → Limpeza → Configuração/Teste → Treinamento no local → NF + Garantia
5. **Diferenciais** (6 cards): Atendimento humanizado Grande Rio, Pagamento facilitado (Pix/cartão/parcelado), Suporte pós-venda, Profissionais certificados, Parceiros oficiais (logos), NF + Garantia 12m (se vendida pela Majtec)
6. **FAQ** (4+ itens expansíveis): Portas antigas, vendem/instalam, funciona sem energia, área atendimento, tempo instalação, manutenção
7. **CTA Final**: Headline + WhatsApp (mensagem pré-preenchida diferente)
8. **Footer**: CNPJ, telefone, WhatsApp float (desktop) / sticky bar (mobile), links úteis
9. **SEO Técnico**: JSON-LD (LocalBusiness, Service, Review, FAQPage), meta tags completas, sitemap.xml, robots.txt, Open Graph / Twitter Cards

## Requisitos Não-Funcionais
- Performance: LCP < 2.5s, CLS < 0.1, TBT < 200ms
- Acessibilidade: WCAG 2.1 AA (contraste, foco, alt text, semântica)
- Responsivo: Mobile-first, breakpoints 640/768/1024/1280
- Dark mode: Opcional (preferência do sistema)
- Sem JavaScript obrigatório para conteúdo crítico (progressive enhancement)

## Integração com Ecossistema Majtec
- WhatsApp Business: mesmo número da Majtec Serviços
- Link para blog: https://fechaduradigitalrj.com.br/blog
- Cross-sell: aquecedores a gás, elétrica residencial, suportes TV
- Garantias: 3 meses mão de obra (com NF); 12 meses se fechadura vendida/faturada pela Majtec

## Convenções do Projeto
- Idioma: Português (pt-BR)
- Tratamento formal: "Sr./Sra." nos textos comerciais
- Cores da marca: Definir palette (ver memory)
- Imagens: WebP/AVIF, lazy loading, placeholders blur
- Fonte: Sistema ou variável (Inter/Roboto/Outfit)

## Estrutura de Pastas (HTML estático — sem build)
```
LP-FDRJ/
├── index.html              # Landing page principal
├── assets/
│   ├── img/                # Imagens otimizadas (WebP)
│   │   ├── hero/           # Hero background/illustration
│   │   ├── instalacoes/    # Fotos instalações reais (thumbs + full)
│   │   ├── depoimentos/    # Avatars clientes
│   │   ├── marcas/         # Logos SVG parceiros (Yale, Elsys, Papaiz, Intelbras, Primebras, Kuanttum, Ezviz)
│   │   └── icons/          # Favicons, apple-touch-icon, og-image
│   └── fonts/              # (opcional) fontes locais se não usar Google Fonts
├── CLAUDE.md               # Este arquivo
├── MEMORY.md               # Memória do projeto
├── robots.txt              # Robots para SEO
├── sitemap.xml             # Sitemap estático
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions deploy Pages
```

## Checklist de Entrega
- [x] `index.html` estruturado e completo (todas as 9 seções)
- [x] Assets reais integrados (**5 fotos WebP** instalações, logo Majtec favicons/og-image, **hero illustration SVG profissional**)
- [x] JSON-LD implementado (LocalBusiness, Service, Review, **FAQPage 5 itens**)
- [x] SEO técnico: meta tags, Open Graph, Twitter Cards, robots.txt, sitemap.xml
- [x] GitHub Actions deploy.yml configurado (branch master)
- [x] Analytics: GA4 (G-9S7NT55ZN8) + Meta Pixel (1332948245019089)
- [x] WhatsApp CTAs: float desktop + sticky bar mobile + links pré-preenchidos
- [x] Acessibilidade: skip link, focus-visible, ARIA labels, prefers-reduced-motion
- [x] **Garantia unificada: 6 meses** (era 12m) em todo o site + JSON-LD
- [x] **Sem menção a manutenção** (Majtec só instala/configura/troca segredo)
- [ ] Preview local testado (`npx serve` ou VS Code Live Server)
- [ ] Validação W3C Validator
- [ ] Lighthouse > 90 (Performance, Accessibility, Best Practices, SEO)
- [ ] Responsivo testado (320px, 768px, 1024px, 1440px)
- [ ] Acessibilidade: axe-core / WAVE sem erros críticos
- [ ] Imagens otimizadas (WebP, <100KB cada, lazy-load) ✅ **confirmado**
- [ ] JSON-LD validado (Rich Results Test / Schema Markup Validator)
- [ ] Deploy GitHub Pages ativo (fdrj.majtecservicos.com.br)
- [ ] Domínio customizado configurado + HTTPS
- [ ] Google Search Console + Google Meu Negócio configurados