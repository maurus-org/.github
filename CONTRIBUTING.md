# Cómo contribuir · Contributing

**ES** · ¡Gracias por querer ayudar! Cualquier aporte cuenta: un error bien explicado, una idea, una traducción o código.
**EN** · Thanks for wanting to help! Every contribution counts: a clear bug report, an idea, a translation or code.

## 1. Antes de empezar · Before you start

- Busca si ya hay un issue sobre lo mismo. · *Check for an existing issue.*
- Para cambios grandes, abre antes un issue para hablarlo. · *For big changes, open an issue first.*
- ¿Dudas? Pregunta en [Discord](https://discord.gg/drtuRctMZ). · *Questions? Ask on Discord.*

## 2. Flujo de trabajo · Workflow

```bash
# 1. Haz un fork y clónalo · Fork and clone
git clone https://github.com/<tu-usuario>/<repo>.git
cd <repo>

# 2. Crea una rama · Create a branch
git switch -c fix/descripcion-corta

# 3. Haz tus cambios y pruébalos · Make and test your changes
#    (cada repo explica en su README cómo instalar y lanzar los tests)

# 4. Commit y push · Commit and push
git commit -m "fix: describe el cambio en una línea"
git push -u origin fix/descripcion-corta
```

5. Abre un pull request rellenando la plantilla. · *Open a pull request using the template.*

## 3. Convenciones · Conventions

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- **Ramas · Branches:** `feat/…`, `fix/…`, `docs/…`.
- **Estilo · Style:** respeta el formateador y el linter de cada repo (Prettier, ESLint, `cargo fmt`, `clippy`, `ruff`…). · *Follow each repo's formatter and linter.*
- **Idioma · Language:** el código y los commits pueden ir en castellano o en inglés; sé coherente con el repo. · *Spanish or English, consistent with the repo.*
- **Secretos · Secrets:** nunca subas claves, tokens, `.env` ni datos personales. · *Never commit keys, tokens, `.env` files or personal data.*

## 4. Revisión · Review

Un miembro de Maurus revisará tu PR. Puede que pidamos cambios: es normal y no es nada personal.
*A Maurus member will review your PR. We may ask for changes: that's normal.*

Al contribuir aceptas el [código de conducta](CODE_OF_CONDUCT.md) y que tu aporte se publique con la licencia del repositorio.
*By contributing you agree to the code of conduct and to license your work under the repository's license.*
