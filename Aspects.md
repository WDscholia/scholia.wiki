Scholia displays content using various aspects, like `author`, `work`, `venue`, and multiple specific `topic` pages like `chemical`.
The `views.py` script has a `classes_to_aspect()` method that will suggest the default aspect to use for that item.

The below lists can be extended by limiting them to a minimal number of wiki sitelinks by adding ```?item wikibase:sitelinks ?sitelinks .```.

# Default aspects for items

The following SPARQL queries can be used to get a list of Wikidata items where we have a fair chance that that
aspect will be suggested. Because the Python code does not use a SPARQL query but a decision tree, it is not a 1-to-1 match.

## Author

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE { ?item wdt:P31 wd:Q5 . }
```

## Clinical trial

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE { ?item wdt:P31 wd:Q30612 . }
```

## Series

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q277759 . }
  UNION
  { ?item wdt:P31 wd:Q2217301 . }
  UNION
  { ?item wdt:P31 wd:Q27785883 . }
}
```

## Venue

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q41298 . }
  UNION
  { ?item wdt:P31 wd:Q737498 . }
  UNION
  { ?item wdt:P31 wd:Q5633421 . }
  UNION
  { ?item wdt:P31 wd:Q1143604 . }
}
```

## Sponsor

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q157031 . }
  UNION
  { ?item wdt:P31 wd:Q10498148 . }
}
```

## Publisher

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q479716 . }
  UNION
  { ?item wdt:P31 wd:Q2085381 . }
  UNION
  { ?item wdt:P31 wd:Q1320047 . }
}
```

## Protein

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q8054 . }
}
```