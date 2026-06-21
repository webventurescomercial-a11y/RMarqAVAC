# Agente_Websites

Fábrica de previews de websites para o processo comercial:
**cold call → reunião → demonstração da preview no Vercel**.

Todos os clientes vivem neste único repositório (monorepo). O agente que
gera os sites (`CLAUDE.md`) e todas as previews estão no mesmo sítio — um
único `git pull` dá acesso a tudo à equipa.

---

## Onde estão os websites dos clientes

```
Agente_Websites/
├── CLAUDE.md            → o agente que gera os sites (instruções)
├── README.md           → este guia
└── clientes/
    ├── Rijocer/
    │   └── index.html
    ├── Voltisigma/
    │   └── index.html
    └── <NovoCliente>/
        └── index.html
```

**Regra única:** cada cliente = uma pasta em `clientes/<NomeCliente>/` com um
`index.html`. O nome da pasta é o nome da empresa em PascalCase, sem espaços
(ex: `clientes/EletroSilva/`).

---

## Primeira vez (cada membro da equipa)

1. Instalar [Claude Code](https://claude.com/claude-code) e o
   [Vercel CLI](https://vercel.com/docs/cli): `npm i -g vercel`
2. Clonar o repositório e abrir a pasta no VSCode
3. `vercel login` (uma vez, com a conta Vercel da equipa)

O agente fica disponível automaticamente — o Claude Code lê o `CLAUDE.md` ao
abrir a pasta.

---

## Criar uma preview nova

1. No Claude Code, enviar todos os dados da empresa numa única mensagem
   (notas da cold call, links, SABI, Google Maps, logo). O agente segue o
   fluxo definido no `CLAUDE.md` e grava `clientes/<NomeCliente>/index.html`.
2. Abrir o `index.html` no browser para validar.

## Pôr a preview online (mostrar na reunião)

A partir de dentro da pasta do cliente:

```bash
cd clientes/<NomeCliente>
vercel            # primeira vez: cria e liga o projeto → URL de preview
vercel --prod     # promove para o domínio principal <nome>.vercel.app
```

O `vercel` cria um ficheiro `.vercel/` local (ignorado pelo git) que liga
aquela pasta ao projeto Vercel. Para voltar a publicar alterações, corre
`vercel --prod` outra vez na mesma pasta.

---

## Fluxo de trabalho em equipa

- **Guardar trabalho:** `git pull` antes de começar, `git push` ao terminar.
- **Deploy:** sempre por Vercel CLI dentro da pasta do cliente. Não é preciso
  criar projetos no dashboard do Vercel — o CLI trata disso.
- **Cliente que fecha:** continua na mesma pasta; basta voltar a correr
  `vercel --prod` para atualizar o site em produção.
