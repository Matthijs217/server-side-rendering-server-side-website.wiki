1. &sort=name
2. https://fdnd.directus.app/items/person/?fields=name&filter[name][_istarts_with]=d
3. https://fdnd.directus.app/items/person/?fields=name&filter[_or][0][name][_starts_with]=D&filter[_or][1][name][_starts_with]=K
4. https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[birthdate][_nnull]
5. https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[year(birthdate)][_eq]=2002
6. https://fdnd.directus.app/items/person/?fields=name,fav_tag&filter[fav_tag][_nnull]&aggregate[count]=*&groupBy=fav_tag


