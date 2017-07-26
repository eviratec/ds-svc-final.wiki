### Get `ResourceOwnerId` and `ResourceUri` for `apps`

```mysql
SELECT 
  U.*,
  
  APP.*,
  
  U.`Id`
    AS `ResourceOwnerId`,
  
  CONCAT_WS('/', '/app', APP.`Id`)
    AS `ResourceUri`
    
FROM
  `users` U
  
LEFT JOIN 
  `apps` APP
    ON APP.`UserId` = U.`Id`

ORDER BY
  U.`Id`
```