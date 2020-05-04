# Fontes de Informação
## Referência Bibliográficos
### Artigo de Periódicos
**Sas  - Três Campos**
configLILACS_Sas_Three.cfg

` <config>`
    `<score minValue="1.0" minFields="1"/>`
    `<score minValue="0.8" minFields="2"/>`
    `<databaseField pos="0"/>`
    `<idField pos="1"/>`
    `<idxNGramField pos="2" name="titulo_artigo"/>`
    `<nGramField    pos="3" name="titulo_revista" minScore="0.6"/>`
    `<exactField    pos="4" name="ano_publicacao" requiredField="titulo_revista"/>`
 `</config>`

**Sas  - Cinco Campos**
configLILACS_Sas_Five.cfg

 `<config>`
    `<score minValue="0.95" minFields="3"/>`/
    `<score minValue="0.8" minFields="4"/>`
    `<databaseField pos="0"/>`
    `<idField pos="1"/>`
    `<idxNGramField pos="2" name="titulo_artigo"/>`
    `<nGramField    pos="3" name="titulo_revista" minScore="0.6"/>`
    `<exactField    pos="4" name="ano_publicacao" requiredField="titulo_revista"/>`
    `<exactField    pos="5" name="volume_fasciculo" requiredField="titulo_revista"/>`
    `<exactField    pos="6" name="numero_fasciculo" requiredField="titulo_revista"/>`
 `</config>`


**Sas  - Sete Campos**
configLILACS_Sas_Seven.cfg

` <config>`
    `<score minValue="0.9" minFields="4"/>`
    `<score minValue="0.7" minFields="5"/>`
    `<databaseField pos="0"/>`
    `<idField pos="1"/>`
    `<idxNGramField pos="2" name="titulo_artigo"/>`
    `<nGramField    pos="3" name="titulo_revista" minScore="0.6"/>`
    `<exactField    pos="4" name="ano_publicacao" requiredField="titulo_revista"/>`
    `<exactField    pos="5" name="volume_fasciculo" requiredField="titulo_revista" match="MAX_SCORE"/>`
    `<exactField    pos="6" name="numero_fasciculo" requiredField="titulo_revista" match="MAX_SCORE"/>`
    `<nGramField    pos="7" name="autores" minScore="0.6"/>`
    `<regExpField   pos="8" name="pagina_inicial" requiredField="titulo_revista" match="MAX_SCORE" patte`
`rn="e?(\d+)" groupNum="1"/>`
 `</config>`

