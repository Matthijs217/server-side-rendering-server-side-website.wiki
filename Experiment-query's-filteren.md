1. &sort=name
2. https://fdnd.directus.app/items/person/?fields=name&filter[name][_istarts_with]=d
3. [https://fdnd.directus.app/items/person/?fields=name&filter={%22_or%22:[{%22name%22:{%22_istarts_with%22:%22d%22}},{%22name%22:{%22_istarts_with%22:%22k%22}}]}](https://fdnd.directus.app/items/person/?fields=name&filter=%7B%22_or%22:[%7B%22name%22:%7B%22_istarts_with%22:%22d%22%7D%7D,%7B%22name%22:%7B%22_istarts_with%22:%22k%22%7D%7D]%7D)
4. https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[birthdate][_nnull]
5. https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[year(birthdate)][_eq]=2002
6. https://fdnd.directus.app/items/person/?fields=name,fav_tag&filter[fav_tag][_nnull]&aggregate[count]=*&groupBy=fav_tag

