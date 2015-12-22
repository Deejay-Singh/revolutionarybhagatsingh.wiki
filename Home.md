# JQL


## Overview

**JQL** is the missing SQL-based query language for *JSON Objects*.  It will always return a JSON object containing the matching elements.


### Syntax

JQL Query | SQL Query
--------- | ---------
`jql.from( regions ).select()` | `SELECT * FROM regions`
`jql.from( properties ).count()` | `SELECT COUNT(*) FROM properties`
`jql.from( markets ).equals( 'market', 'Ireland' ).select()` | `SELECT * FROM markets WHERE market = 'Ireland'`
`jql.from( properties ).contains( 'name', 'tech' ).select();` | `SELECT * FROM properties WHERE name LIKE '%tech%'`
`jql.from( media_owners ).starts( 'media_owner', 'Tech' ).or().starts( 'type', 'Tier' ).select();`| `SELECT * FROM media_owners WHERE media_owner LIKE 'Tech%' OR type LIKE 'Tier%'`
`jql.from( markets ).greater( 'id', 8918 ).select();` | `SELECT * FROM markets WHERE id > 8918`
`jql.from( markets ).notGreater( 'id', 8918 ).select();` | `SELECT * FROM markets WHERE id <= 8918`
`jql.from( markets ).sort( 'market' ).select();` | `SELECT * FROM markets ORDER BY market ASC`
`jql.from( markets ).sort( '-market' ).select();`| `SELECT * FROM markets ORDER BY market DESC`
`jql.from( markets ).sort( 'market', '-region' ).select();` | `SELECT * FROM markets ORDER BY market ASC, region DESC`


### Notes
1.  JQL is case-insensitive in nature when comparing strings.  In case you want to use strict case-matching, invoke, `useCase()`.
2.  This is still a beta.  So, be double sure.  Read the code and contribute.