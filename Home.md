# Dutch

https://wiki.openstreetmap.org/wiki/Name_finder:Abbreviations#Nederlands_-_Dutch
http://www.orangesmile.com/common/img_city_maps/amsterdam-map-0.jpg

```csv
Zandstraat,Zandstr.
Sint-Paulusstraat,St.-Paulusstr.
Grotesteenweg,Grotestwg
```

```pgsql
CREATE or REPLACE FUNCTION osml10n_street_abbrev_nl(longname text) RETURNS TEXT AS $$
 DECLARE
  abbrev text;
 BEGIN
  abbrev=regexp_replace(longname,'Broeder','Br.');
  abbrev=regexp_replace(longname,'Koningin\M','Kon.');
  abbrev=regexp_replace(longname,'Koning\M','Kon.');
  abbrev=regexp_replace(longname,'Sint[-\M]','St.');
  abbrev=regexp_replace(longname,'Van De([nr])?\M', 'V. D.')
  abbrev=regexp_replace(longname,'Van ','V. ');
  abbrev=regexp_replace(longname,'Vrouwe ','Vr. ');

  abbrev=regexp_replace(longname,'gracht\M','gr.');
  abbrev=regexp_replace(longname,'laan\M','ln');
  abbrev=regexp_replace(longname,'markt','mkt.');
  abbrev=regexp_replace(longname,'straat\M','str.');
  abbrev=regexp_replace(longname,'steenweg\M','stwg.')
  return abbrev;
 END;
$$ LANGUAGE 'plpgsql' IMMUTABLE;

CREATE or REPLACE FUNCTION osml10n_street_abbrev_hr(longname text) RETURNS TEXT AS $$
 DECLARE
  abbrev text;
 BEGIN
  abbrev=regexp_replace(longname,'utca','u.');
  return abbrev;
 END;
$$ LANGUAGE 'plpgsql' IMMUTABLE;
```