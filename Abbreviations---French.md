# Streets

|                                     Sample (long)                                     |                                 Sample (short)                                  | Types de rues | Abbrev. |   RegExp   | Test |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------- | ----------- | --------------- | ------ |
| -                                                                                     |                                                                                 | Autoroute     | Aut         |   |        |
| [Avenue de la Gare](https://b.tile.openstreetmap.org/18/136280/92412.png)             | [Av. de la Gare](https://b.tile.openstreetmap.de/18/136280/92412.png)           | Avenue | Av.         | ^Avenue\M | Yes    |
| [Boulevard de Pérolles](https://c.tile.openstreetmap.org/18/136279/92414.png)         | [Bd de Pérolles](https://c.tile.openstreetmap.de/18/136279/92414.png)           | Boulevard | Bd          | ^Boulevard\M | Yes    |
| -                                                                                     |                                                                                 | Carré         | Car-        |                 |        |
| -                                                                                     |                                                                                 | Carrefour     | Carref.     |                 |        |
| -                                                                                     |                                                                                 | Centre        | C.          |                 |        |
| [Chemin des Bains](https://c.tile.openstreetmap.org/17/68142/46206.png)             | [Ch. des Bains](https://c.tile.openstreetmap.de/17/68142/46206.png) | Chemin        | Ch.         | ^Chemin\M | Yes |
| -                                                                                     |                                                                                 | Circuit       | Circt.      |                 |        |
| -                                                                                     |                                                                                 | Concession    | Conc        |                 |        |
| -                                                                                     |                                                                                 | Cul-de-sac    | Cds         |                 |        |
| -                                                                                     |                                                                                 | Diversion     | Divers.     |                 |        |
| -                                                                                     |                                                                                 | Échangeur     | Éch.        |                 |        |
| [Esplanade de l'Ancienne Gare](https://d.tile.openstreetmap.org/19/272557/184828.png) | [Espl. de l'Ancienne Gare](https://d.tile.openstreetmap.de/19/272557/184828.png) | Esplanade     | Espl.       | ^Esplanande\M | Yes  |
| -                                                                                     |                                                                                 | Extension     | Ext fr      |                 |        |
| [Impasse de la forêt](https://c.tile.openstreetmap.org/16/34073/23100.png)            | [Imp. de la forêt](https://c.tile.openstreetmap.de/16/34073/23100.png)          | Impasse       | Imp.        | ^Impasse\M |        |
| [Passage de Cardinal](https://b.tile.openstreetmap.org/18/136276/92417.png)           | [Pass. de Cardinal](https://b.tile.openstreetmap.de/18/136276/92417.png)        | Passage       | Pass.       | ^Passage\M  |        |
| -                                                                                     |                                                                                 | Plateau       | Plat        |                 |        |
| -                                                                                     |                                                                                 | Point         | Pt          |                 |        |
| [Promenade Guintzet](https://b.tile.openstreetmap.org/16/34068/23102.png)| [Prom. Guintzet](https://b.tile.openstreetmap.de/16/34068/23102.png) | Promenade     | Prom,       |                 | No       |
| -                                                                                     |                                                                                 | Rond-point    | Rdpt        |                 |        |
| [Route de Marly](https://b.tile.openstreetmap.org/16/34071/23106.png)                 | [Rte de Marly](https://b.tile.openstreetmap.de/16/34071/23106.png)              | Route         | Rte         | ^Route\M | Yes    |
| [Ruelle des Tonneliers](https://b.tile.openstreetmap.org/17/66943/44271.png)          | [Rle des Tonneliers](https://b.tile.openstreetmap.de/17/66943/44271.png)        | Ruelle        | Rle         | ^Ruelle\M | Yes    |
| [Sentier du Stand](https://a.tile.openstreetmap.org/18/136284/92403.png)          | [Sent. du Stand](https://a.tile.openstreetmap.de/18/136284/92403.png)        | Sentier       | Sent.       | ^Sentier\M | Yes    |
| -                                                                                     |                                                                                 | Terrasse      | Tsse        |                 |        |

# Code from OSM-FR
Fetched and reformated from https://github.com/cquest/osmfr-cartocss/blob/master/functions.sql

```pgsql
--
-- Name: fr_abbrev(text); Type: FUNCTION; Schema: public; Owner: postgres
--
CREATE OR REPLACE FUNCTION fr_abbrev(longtext) RETURNS TEXT AS $$
 DECLARE
  abbrev text;
 BEGIN
    abbrev = longtext;
    abbrev = replace($abbrev,'lémentaire ','lem. ');
    abbrev = replace($abbrev, 'econdaire ','econd. ');
    abbrev = replace($abbrev, 'rimaire ','rim. ');
    abbrev = replace($abbrev, 'aternelle ','at. ');
    abbrev = replace($abbrev, 'ommerciale ','omm. ');
    abbrev = replace($abbrev, 'Direction ','Dir. ');
    abbrev = replace($abbrev, 'Chapelle ','Chap. ');
    abbrev = replace($abbrev, 'Cathédrale ','Cath. ');
    abbrev = replace($abbrev, ' Notre-Dame ',' N.D. ');

    abbrev = replace($abbrev, 'Avenue ','Av. ');
    abbrev = replace($abbrev, 'Boulevard ','Bd. ');
    abbrev = replace($abbrev, 'Esplanade ','Espl. ');
    abbrev = replace($abbrev, 'Faubourg ','Fbg. ');
    abbrev = replace($abbrev, 'Passage ','Pass. ');
    abbrev = replace($abbrev, 'Place ','Pl. ');
    abbrev = replace($abbrev, 'Promenade ','Prom. ');
    abbrev = replace($abbrev, 'Impasse ','Imp. ');

    abbrev = replace($abbrev, 'Square ','Sq. ');

    abbrev = replace($abbrev, 'Centre Commercial ','CCial. ');
    abbrev = replace($abbrev, 'Immeuble ','Imm. ');
    abbrev = replace($abbrev, 'Lotissement ','Lot. ');
    abbrev = replace($abbrev, 'Résidence ','Rés. ');
    abbrev = replace($abbrev, 'Zone Industrielle ','ZI. ');
    abbrev = replace($abbrev, 'Adjudant ','Adj. ');
    abbrev = replace($abbrev, 'Agricole ','Agric. ');
    abbrev = replace($abbrev, 'Arrondissement','Arrond.');
    abbrev = replace($abbrev, 'Aspirant ','Asp. ');
    abbrev = replace($abbrev, 'Colonel ','Col. ');
    abbrev = replace($abbrev, 'Commandant ','Cdt. ');
    abbrev = replace($abbrev, 'Commercial ','Cial. ');
    abbrev = replace($abbrev, 'Coopérative ','Coop. ');
    abbrev = replace($abbrev, 'Division ','Div. ');
    abbrev = replace($abbrev, 'Docteur ','Dr. ');
    abbrev = replace($abbrev, 'Général ','Gén. ');
    abbrev = replace($abbrev, 'Institut ','Inst. ');
    abbrev = replace($abbrev, 'Faculté ','Fac. ');
    abbrev = replace($abbrev, 'Laboratoire ','Labo. ');
    abbrev = replace($abbrev, 'Lieutenant ','Lt. ');
    abbrev = replace($abbrev, 'Maréchal ','Mal. ');
    abbrev = replace($abbrev, 'Ministère ','Min. ');
    abbrev = replace($abbrev, 'Monseigneur ','Mgr. ');
    abbrev = replace($abbrev, 'Médiathèque ','Médiat. ');
    abbrev = replace($abbrev, 'Bibliothèque ','Bibl. ');
    abbrev = replace($abbrev, 'Tribunal ','Trib. ');
    abbrev = replace($abbrev, 'Observatoire ','Obs. ');
    abbrev = replace($abbrev, 'Périphérique ','Périph. ');
    abbrev = replace($abbrev, 'Préfecture ','Préf. ');
    abbrev = replace($abbrev, 'Président ','Pdt. ');
    abbrev = replace($abbrev, 'Régiment ','Rgt. ');
    abbrev = replace($abbrev, 'Saint-','Sᵗ-');
    abbrev = replace($abbrev, 'Sainte-','Sᵗᵉ-');
    abbrev = replace($abbrev, 'Sergent ','Sgt. ');
    abbrev = replace($abbrev, 'Université ','Univ. ');

    abbrev = regexp_replace($abbrev, 'Communauté d.[Aa]gglomération','Comm. d''agglo. ');
    abbrev = regexp_replace($abbrev, 'Communauté [Uu]rbaine ','Comm. urb. ');
    abbrev = regexp_replace($abbrev, 'Communauté de [Cc]ommunes ','Comm. comm. ');
    abbrev = regexp_replace($abbrev, 'Syndicat d.[Aa]gglomération ','Synd. d''agglo. ');
    abbrev = regexp_replace($abbrev, '^Chemin ','Ch. ');
    abbrev = regexp_replace($abbrev, '^Institut ','Inst. ');
    abbrev = regexp_replace($abbrev, 'Zone d.[Aa]ctivité.? [Éeée]conommique.? ','Z.A.E. ');
    abbrev = regexp_replace($abbrev, 'Zone d.[Aa]ctivité.? ','Z.A. ');
    abbrev = regexp_replace($abbrev, 'Zone [Aa]rtisanale ','Zone Art. ');
    abbrev = regexp_replace($abbrev, 'Zone [Ii]ndustrielle ','Z.I. ');
    abbrev = regexp_replace($abbrev, ' [Pp]ubli(c|que) ',' Publ. ');
    abbrev = regexp_replace($abbrev, ' [Pp]rofessionnel(|le) ',' Prof. ');
    abbrev = regexp_replace($abbrev, ' [Tt]echnologique ',' Techno. ');
    abbrev = regexp_replace($abbrev, ' [Pp]olyvalent ',' Polyv. ');
    abbrev = regexp_replace($abbrev, '[EÉeé]tablissement(|s) ','Éts. ');
    abbrev = regexp_replace($abbrev, ' [Mm]unicipal(|e) ',' Munic. ');
    abbrev = regexp_replace($abbrev, ' [Dd]épartemental(|e) ',' Départ. ');
    abbrev = regexp_replace($abbrev, ' [Ii]ntercommunal(|le) ',' Interco. ');
    abbrev = regexp_replace($abbrev, ' [Rr]égional(|e) ',' Région. ');
    abbrev = regexp_replace($abbrev, ' [Ii]nterdépartemental(|e) ',' Interdép. ');
    abbrev = regexp_replace($abbrev, ' [Hh]ospitali(er|ère) ',' Hospit. ');
    abbrev = regexp_replace($abbrev, ' [EÉeé]lectrique ',' Élect. ');
    abbrev = regexp_replace($abbrev, ' [Ss]upérieur(|e) ',' Sup. ');
    abbrev = regexp_replace($abbrev, '^[Bb][aâ]timent ','Bât. ');
    abbrev = regexp_replace($abbrev, '[Aa]éronautique ','Aéron. ');

    return abbrev;
    
$$ LANGUAGE 'plpgsql' IMMUTABLE;
```