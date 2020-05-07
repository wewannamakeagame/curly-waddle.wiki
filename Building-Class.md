PSEUDOCODE:

`abstract class Building{` 
 `const timeToConstruct `</br>
    `const health`
    `defense stat`
    `Mesh buildingMesh`
    `TakeDamage()`
    
`}`
`class farm : building{`
    `}`
`class OffensiveBuilding : Building{`
    `attack stat`
    `damagepersecond`
    `Attack()`
`}`
`ArcherTower.TakeDamage()`