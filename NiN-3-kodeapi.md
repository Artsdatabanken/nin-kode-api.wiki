## Datamodell

Datamodellen er delt inn i 2 diagrammer en for type-klasser og en for variabel-klasser:


### ER-diagram, Type 
![NiN3 0 ERDiagram_type drawio](https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/4fdf6815-4705-4c81-b9ac-166ce0c94fe3)
<a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/4fdf6815-4705-4c81-b9ac-166ce0c94fe3" target="_blank">:mag: Større bilde</a>

### ER-diagram, Variabel

![NIN3 0 ERDiagram_Variabel drawio (1)](https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/779048fa-3a8b-480b-bf9b-675d454b8498)
<a href="https://github.com/Artsdatabanken/nin-kode-api/assets/5111069/779048fa-3a8b-480b-bf9b-675d454b8498" target="_blank">:mag: Større bilde</a>


Konverteringer:
- Typeklasser: Hovedtypegruppe, hovedtype og grunntype har en løst knyttet relasjon til konverteringer via Kode og Klasse(Enum)
- Variabelklasser: Variabelnavn og trinn har en løst knyttet relasjon til konverteringer via Kode og Klasse(enum)