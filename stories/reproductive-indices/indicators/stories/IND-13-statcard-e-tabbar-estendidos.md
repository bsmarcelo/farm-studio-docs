---
id: IND-13
title: Estender StatCard e TabBar (ARIA e setas)
type: feature
phase: M3
effort: M
depends_on: []
spec: [Componentes novos e ajustes, Estados e acessibilidade]
status: done
---

# Estender StatCard e TabBar (ARIA e setas)

## Descrição

**Como** usuário de teclado ou leitor de tela, **quero** abas navegáveis por setas e cartões com meta e amostra visíveis, **para que** a tela seja acessível e legível.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Componentes novos e ajustes](../../SDD-reproductive-indices-screen.md#componentes-novos-e-ajustes)
- [Estados e acessibilidade](../../SDD-reproductive-indices-screen.md#estados-e-acessibilidade)

## Critérios de Aceite

- [x] CA-01: `StatCard` aceita, de forma compatível, `hint` (meta e n), selo de status em texto e variante de valor maior; usos atuais não mudam.
- [x] CA-02: `TabBar` ganha `role="tablist"`, `role="tab"`, `aria-selected`, `aria-controls` e `role="tabpanel"` para o conteúdo.
- [x] CA-03: Setas esquerda e direita, `Home` e `End` movem o foco e a seleção; só a aba ativa tem `tabindex=0`.
- [x] CA-04: Stories dos dois componentes e testes de unidade (incluindo a navegação por teclado).
- [x] CA-05: Nenhum uso atual do `TabBar` ou do `StatCard` quebra; stories existentes continuam passando.

## Descrição Técnica

### Frontend
- Componentes em `shared/components/ui`. Tokens do `STYLE_GUIDE.md` (`rounded-md`, números em `font-mono`).
