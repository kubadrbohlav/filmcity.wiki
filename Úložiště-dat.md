MySQL databáze
## Tabulky
* categories
* options
* posts
* ratings
* users

## Struktura tabulek

### categories
| Název | Typ | Nulový | Výchozí hodnota |
| ----- | --- | ------ | --------------- |
| id | int(11) AUTO_INCREMENT | Ne | Žádná |
| name | varchar(20) | Ne | Žádná |
| slug | varchar(20) | Ne | Žádná |
| icon | varchar(100) | Ne | Žádná |

**PRIMARY KEY:** id<br>
**UNIQUE KEY:** slug<br>

### options
| Název | Typ | Nulový | Výchozí hodnota |
| ----- | --- | ------ | --------------- |
| option_id | int(11) AUTO_INCREMENT | Ne | Žádná |
| blog_name | varchar(40) | Ne | Žádná |
| blog_url | varchar(40) | Ne | Žádná |
| root_path | varchar(50) | Ne | Žádná |

**PRIMARY KEY:** option_id<br>
// Tato tabulka má pouze jeden řádek

### posts
| Název | Typ | Nulový | Výchozí hodnota |
| ----- | --- | ------ | --------------- |
| id | int(11) AUTO_INCREMENT | Ne | Žádná |
| title | mediumtext | Ne | Žádná |
| description | longtext | Ne | Žádná |
| image | varchar(100) | Ano | NULL |
| author | int(11) | Ne | Žádná |
| category | int(11) | Ne | Žádná |
| created | timestamp | Ne | CURRENT_TIMESTAMP |

**PRIMARY KEY:** id<br>
**FOREIGN KEYS:**<br>
category = posts.id<br>
author = users.id