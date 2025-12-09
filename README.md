# 📚 Guia d'Inici Ràpid per a mdBook

Benvinguts al món de la creació de llibres electrònics i documentació espectacular amb **mdBook**\!

Aquesta eina transforma arxius Markdown senzills en un lloc web de navegació ràpida i elegant. Seguiu aquesta guia per aprendre a construir i publicar el vostre propi llibre.

-----

## 🚀 Pas 1: Instal·lació de mdBook

Abans de començar, hem d'instal·lar l'eina **mdBook** al vostre sistema.

### 1\. Requisits (Recomanat)

Assegureu-vos que teniu instal·lat **Rust** al vostre sistema. És la forma més senzilla d'obtenir mdBook.
Si no el teniu, podeu instal·lar-lo des de [rustup.rs](https://rustup.rs/).

### 2\. Instal·lació amb Cargo (Recomanat)

Un cop tingueu Rust, podeu instal·lar mdBook fàcilment utilitzant el gestor de paquets de Rust, `cargo`:

```bash
cargo install mdbook
```

**Alternativa:** Si no voleu instal·lar Rust, podeu descarregar l'executable precompilat des de la pàgina de [releases de GitHub de mdBook](https://github.com/rust-lang/mdBook/releases).

-----

## ✨ Pas 2: Creació del Projecte (El vostre Llibre)

Ara crearem l'estructura inicial del vostre llibre.

### 1\. Inicialitzar el Llibre

Obriu la vostra terminal i navegueu fins al directori on voleu crear el llibre. Utilitzeu la comanda `init`:

```bash
mdbook init el_meu_gran_llibre
```

Substituïu `el_meu_gran_llibre` pel nom que vulgueu per al vostre projecte.

### 2\. Estructura del Directori

Aquesta comanda crearà una nova carpeta (`el_meu_gran_llibre`) amb l'estructura bàsica:

```
el_meu_gran_llibre/
├── book.toml
└── src/
    ├── chapter_1.md
    └── SUMMARY.md
```

  * **`book.toml`**: És el fitxer de **configuració** del vostre llibre (títol, idioma, etc.).
  * **`src/`**: Aquesta carpeta conté **tots els vostres fitxers Markdown** (el contingut del llibre).
  * **`src/SUMMARY.md`**: Aquest fitxer és el **cor del vostre llibre**. Defineix l'estructura, l'ordre i els títols de tots els capítols.

-----

## 📝 Pas 3: Creació de Contingut

El contingut del vostre llibre es fa amb fitxers Markdown estàndard dins de la carpeta `src/`.

### 1\. El Fitxer `SUMMARY.md`

Aquest fitxer controla la taula de continguts (TOC) del llibre. Cada línia `* [Títol](ruta/al/fitxer.md)` esdevé un capítol.

**Exemple de `src/SUMMARY.md`:**

```markdown
# Summary

[Introducció](README.md)

# Part I: Conceptes Bàsics

* [Què és mdBook?](basics/que_es.md)
* [La sintaxi Markdown](basics/markdown_sintaxi.md)

# Part II: Publicació

* [Generar el Llibre](publishing/generar.md)
* [Servidor Local](publishing/servidor_local.md)
```

**Nota important:** Si un fitxer Markdown (com `basics/que_es.md`) no està llistat a `SUMMARY.md`, **no apareixerà** al llibre final.

### 2\. Creació de Capítols

Creeu els fitxers Markdown referenciats a `SUMMARY.md` dins de la carpeta `src/`.

**Exemple:** Per al capítol `Què és mdBook?`, hauríeu de crear la carpeta `src/basics/` i el fitxer `src/basics/que_es.md`.

**Exemple de `src/basics/que_es.md`:**

```markdown
# Què és mdBook?

mdBook és una utilitat de línia de comandes per crear llibres de documentació a partir de fitxers **Markdown**.

## Característiques

* Format net i modern.
* Cerca integrada.
* Fàcil d'utilitzar!
```

-----

## 🖥️ Pas 4: Visualització Local (Development)

Durant el desenvolupament, podeu veure els canvis en temps real al vostre navegador.

### 1\. Iniciar el Servidor

Executeu aquesta comanda des de la **carpeta arrel** del vostre llibre (`el_meu_gran_llibre`):

```bash
mdbook serve
```

### 2\. Accés

mdBook iniciarà un servidor web local (normalment a **http://localhost:3000**).

  * **Canvis en temps real:** Aquesta comanda s'executa contínuament. Cada vegada que deseu un fitxer Markdown, el navegador es recarregarà automàticament per mostrar els canvis.
  * **Per aturar el servidor:** Premeu `Ctrl + C` a la terminal.

-----

## 📦 Pas 5: Generació del Llibre (Publicació)

Quan estigui llest, heu de generar la versió final del llibre (els fitxers HTML).

### 1\. Comanda de Construcció (Build)

Executeu la comanda `build` des de la **carpeta arrel** del vostre llibre:

```bash
mdbook build
```

### 2\. Resultat

Aquesta comanda crea una nova carpeta anomenada **`book/`** a la vostra arrel.

```
el_meu_gran_llibre/
├── book/ <--- EL VOSTRE LLIBRE FINAL (HTML, CSS, JS)
├── book.toml
└── src/
    └── ...
```

  * La carpeta **`book/`** conté tots els fitxers **HTML, CSS i JavaScript** necessaris per mostrar el vostre llibre.
  * Podeu pujar el contingut d'aquesta carpeta a qualsevol servidor web (com GitHub Pages) per publicar el vostre llibre\!

-----

## ✅ Resum de Comandes Essencials

| Comanda | Funció | Notes |
| :--- | :--- | :--- |
| `mdbook init [NOM]` | Crea un nou projecte de llibre. | Crea `book.toml` i `src/`. |
| `mdbook serve` | Inicia un servidor web local amb recàrrega automàtica. | Útil per al desenvolupament. |
| `mdbook build` | Genera la versió final (HTML, CSS, JS) del llibre. | El resultat es troba a la carpeta **`book/`**. |
