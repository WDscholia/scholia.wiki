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

## Project

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q170584 . }
  UNION
  { ?item wdt:P31 wd:Q1298668 . }
}
```


## Gene

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q7187 . }
}
```

## Work

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q571 . } UNION
  { ?item wdt:P31 wd:Q49848 . } UNION
  { ?item wdt:P31 wd:Q187685 . } UNION
  { ?item wdt:P31 wd:Q191067 . } UNION
  { ?item wdt:P31 wd:Q815382 . } UNION
  { ?item wdt:P31 wd:Q871232 . } UNION
  { ?item wdt:P31 wd:Q253623 . } UNION
  { ?item wdt:P31 wd:Q580922 . } UNION
  { ?item wdt:P31 wd:Q685935 . } UNION
  { ?item wdt:P31 wd:Q947859  . } UNION
  { ?item wdt:P31 wd:Q1266946 . } UNION
  { ?item wdt:P31 wd:Q1778788 . } UNION
  { ?item wdt:P31 wd:Q1907875 . } UNION
  { ?item wdt:P31 wd:Q1980247 . } UNION
  { ?item wdt:P31 wd:Q3331189 . } UNION
  { ?item wdt:P31 wd:Q4119870 . } UNION
  { ?item wdt:P31 wd:Q5707594 . } UNION
  { ?item wdt:P31 wd:Q10870555 . } UNION
  { ?item wdt:P31 wd:Q10885494 . } UNION
  { ?item wdt:P31 wd:Q13442814 . } UNION
  { ?item wdt:P31 wd:Q7318358 . } UNION
  { ?item wdt:P31 wd:Q15621286 . } UNION
  { ?item wdt:P31 wd:Q17928402 . } UNION
  { ?item wdt:P31 wd:Q21481766 . } UNION
  { ?item wdt:P31 wd:Q23927052 . } UNION
  { ?item wdt:P31 wd:Q30070590 . } UNION
  { ?item wdt:P31 wd:Q43305660 . } UNION
  { ?item wdt:P31 wd:Q45182324 . } UNION
  { ?item wdt:P31 wd:Q47461344 . } UNION
  { ?item wdt:P31 wd:Q54670950 . } UNION
  { ?item wdt:P31 wd:Q56119332 . } UNION
  { ?item wdt:P31 wd:Q58632367 . } UNION
  { ?item wdt:P31 wd:Q64548048 . } UNION
  { ?item wdt:P31 wd:Q110716513 . }
}
```

## Award

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q7191 . } UNION
  { ?item wdt:P31 wd:Q193622 . } UNION
  { ?item wdt:P31 wd:Q230788 . } UNION
  { ?item wdt:P31 wd:Q378427 . } UNION
  { ?item wdt:P31 wd:Q618779 . } UNION
  { ?item wdt:P31 wd:Q1364556 . } UNION
  { ?item wdt:P31 wd:Q1407225 . } UNION
  { ?item wdt:P31 wd:Q1709894 . } UNION
  { ?item wdt:P31 wd:Q1792571 . } UNION
  { ?item wdt:P31 wd:Q1829324 . } UNION
  { ?item wdt:P31 wd:Q4220917 . } UNION
  { ?item wdt:P31 wd:Q11448906 . } UNION
  { ?item wdt:P31 wd:Q15383322 . }
}
```

## Organization

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q3918 . } UNION
  { ?item wdt:P31 wd:Q31855 . } UNION
  { ?item wdt:P31 wd:Q38723 . } UNION
  { ?item wdt:P31 wd:Q162633 . } UNION
  { ?item wdt:P31 wd:Q414147 . } UNION
  { ?item wdt:P31 wd:Q484652 . } UNION
  { ?item wdt:P31 wd:Q748019 . } UNION
  { ?item wdt:P31 wd:Q875538 . } UNION
  { ?item wdt:P31 wd:Q902104 . } UNION
  { ?item wdt:P31 wd:Q955824 . } UNION
  { ?item wdt:P31 wd:Q1371037 . } UNION
  { ?item wdt:P31 wd:Q2467461 . } UNION
  { ?item wdt:P31 wd:Q3354859 . } UNION
  { ?item wdt:P31 wd:Q4358176 . } UNION
  { ?item wdt:P31 wd:Q7315155 . } UNION
  { ?item wdt:P31 wd:Q15936437 . } UNION
  { ?item wdt:P31 wd:Q23002054 . } UNION
  { ?item wdt:P31 wd:Q29300714 . }
}
```

## Event series

```sparql
```

## Event

```sparql
```

## Disease

```sparql
```

## Chemical

```sparql
```

## Chemical element

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q11344 . }
}
```

## Chemical class

```sparql
```

## Ontology

```sparql
```

## Pathway

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q2996394 . } UNION
  { ?item wdt:P31 wd:Q4915012 . }
}
```

## Taxon

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q16521 . }
}
```

## Dataset

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q1172284 . }
}
```

## Event (2nd time)

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q46855 . } UNION
  { ?item wdt:P31 wd:Q625994 . } UNION
  { ?item wdt:P31 wd:Q2020153 . } UNION
  { ?item wdt:P31 wd:Q40444998 . }
}
```

## Software

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q341 . } UNION
  { ?item wdt:P31 wd:Q7397 . } UNION
  { ?item wdt:P31 wd:Q1639024 . } UNION
  { ?item wdt:P31 wd:Q21127166 . } UNION
  { ?item wdt:P31 wd:Q21129801 . } UNION
  { ?item wdt:P31 wd:Q24529812 . }
}
```

## Use

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q22811662 . }
}
```

## Complex

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q420927 . } UNION
  { ?item wdt:P31 wd:Q22325163 . }
}
```

## Podcast

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q24634210 . }
}
```

## Podcast season

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q69154911 . }
}
```

## Podcast episode

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q61855877 . }
}
```

## Wikiproject

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wd: <http://www.wikidata.org/entity/>
SELECT DISTINCT ?item WHERE {
  { ?item wdt:P31 wd:Q16695773 . }
}
```
