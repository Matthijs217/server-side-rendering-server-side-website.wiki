## Data filteren

1. &sort=name
2. https://fdnd.directus.app/items/person/?fields=name&filter[name][_istarts_with]=d
3. https://fdnd.directus.app/items/person/?fields=name&filter[_or][0][name][_starts_with]=D&filter[_or][1][name][_starts_with]=K
4. https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[birthdate][_nnull]
5. https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[year(birthdate)][_eq]=2002
6. https://fdnd.directus.app/items/person/?fields=name,fav_tag&filter[fav_tag][_nnull]&aggregate[count]=*&groupBy=fav_tag

## Template filters in liquid

1. Append = met append kan je iets achter je string plakken. (  {{ "40" | append: "test" }} = 40test
2. Uppercase = Upcase is eigenlijk wat ik al gebruik in mijn CSS. Als ik bijvoorbeeld {{ task.title | upcase }} doe word de titel upcase
3. Prepend = Met prepend kan je iets voor je tekst zeggen. Dus {{ "appel", "banaan" | prepend: "test: " }} = test: Appel, banaan
4. Replace = Met replace kan je woorden vervangen {{ "test hoi test" | replace: "hoi", "test" }} = test test test
5. Truncate = Truncate ga ik zeker nodig hebben met de vacature description. Hij kapt namelijk de woorden af en zet erachter wat je zelf wilt. {{ vacancie.description | truncate: 20, ".." }} = test test test..

