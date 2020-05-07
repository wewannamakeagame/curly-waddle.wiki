PSEUDOCODE:

`abstract class Building{` 
 `const timeToConstruct `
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