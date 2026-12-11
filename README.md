# Shelf Graph

A personal library catalog for two bookshelves (poetry, Polish literature, Beat writers, comics, art books), presented as a table plus an interactive relationship graph.

## Version 1: simple web app (this folder)
- Single file: `index.html`. No build step and no dependencies. Open it in a browser or publish it with GitHub Pages.
- Records have UIDs (BK, AU, SU, PB, SR prefixes). Authors are shown last name first.
- Data is embedded in the page. Titles were transcribed from spine photos and still need checking against title pages.

## Roadmap
1. Move the data out of the page into `data/catalog.csv`.
2. Model it in RDF (BIBFRAME for Work/Instance/Item, SKOS for subjects) and validate with SHACL.
3. Link authors and works to Wikidata (`skos:exactMatch`) and cache selected properties.
4. Add a natural-language query layer that maps questions to predefined, ontology-grounded queries.

## License
Add a license of your choice (for example MIT for code, CC BY for data).
