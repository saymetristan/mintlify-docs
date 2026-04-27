# Veripay Docs (Mintlify)

Documentación pública de Veripay servida por [Mintlify](https://mintlify.com).

- **Repo:** [`saymetristan/mintlify-docs`](https://github.com/saymetristan/mintlify-docs) (este repo, dedicado para Mintlify)
- **URL pública:** <https://docs.veripay.datagora.mx>
- **Código del producto:** repo `veripay` (Next.js gateway)

## Estructura

```
.
├── docs.json                   # Config global Mintlify (tema, navbar, navegación, OpenAPI)
├── index.mdx                   # Landing
├── quickstart.mdx              # Primera llamada en 5 min
├── concepts/
│   ├── authentication.mdx
│   ├── rate-limits.mdx
│   ├── errors.mdx
│   └── inference.mdx
├── guides/
│   ├── api-keys.mdx
│   ├── examples.mdx
│   └── changelog.mdx
├── api-reference/
│   ├── introduction.mdx
│   └── openapi.json            # Spec OpenAPI 3.1 → autogenera todas las páginas
├── logo/
│   ├── light.svg
│   └── dark.svg
└── favicon.svg
```

## Desarrollo local

```bash
# Instalar CLI (Node 20+)
npm i -g mint

# Desde la raíz del repo
mint dev
# → http://localhost:3000
```

## Validar OpenAPI y links

```bash
mint validate          # Valida openapi.json
mint broken-links      # Detecta links rotos
```

## Deploy

Mintlify despliega automáticamente al hacer push al branch principal una vez que conectes el repo en <https://dashboard.mintlify.com>.

### Setup inicial (una sola vez)

1. Conectar este repo (`saymetristan/mintlify-docs`) en <https://dashboard.mintlify.com>.
2. Root del proyecto Mintlify: **`/`** (la raíz del repo).
3. Configurar el dominio personalizado `docs.veripay.datagora.mx` con CNAME a `cname.mintlify.app`.
4. Confirmar que el preview en `<project>.mintlify.app` se vea bien antes de propagar el dominio.

### CI

Cada `git push` a `main` dispara un nuevo deploy automático. No necesitas action manual.

## Migración desde Docusaurus

Esta documentación reemplaza el sitio Docusaurus que vivía en `check-cep/docs/`. La equivalencia de páginas es:

| Docusaurus | Mintlify |
| --- | --- |
| `index.md` | `index.mdx` |
| `quickstart.md` | `quickstart.mdx` |
| `auth.md` | `concepts/authentication.mdx` |
| `rate-limit.md` | `concepts/rate-limits.mdx` |
| `errors.md` | `concepts/errors.mdx` |
| `examples.md` | `guides/examples.mdx` |
| `advanced/inference.md` | `concepts/inference.mdx` |
| `api/*.md` + `reference.mdx` | `api-reference/openapi.json` (autogen) |
| `changelog.md` | `guides/changelog.mdx` |
| `env.md` | (eliminado — eran vars del backend Python legacy) |

Las URLs nuevas no preservan los paths viejos. Si necesitas redirects para SEO, agrégalos en `docs.json → redirects`.
