# Filtering events by tags

Get events having "Musik" as tag:

```
https://api.detskeriaarhus.dk/api/events.jsonld?tags=Musik
```

Get events having _both_ "Musik" _and_ "Koncert" as tag:

```
https://api.detskeriaarhus.dk/api/events.jsonld?tags=Musik,Koncert
```

Get events having _either_ "Musik" _or_ "Koncert" as tag:

```
https://api.detskeriaarhus.dk/api/events.jsonld?tags[]=Musik&tags[]=Koncert
```