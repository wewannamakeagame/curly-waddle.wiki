PSEUDOCODE:

`abstract class Building{`<br/> 
 `const timeToConstruct`<br/>
    `const health`<br/>
    `defense stat`<br/>
    `Mesh buildingMesh`<br/>
    `TakeDamage()`<br/>
    
`}`<br/>
`class farm : building{`<br/>
    `}`<br/>
`class OffensiveBuilding : Building{`<br/>
    `attack stat`<br/>
    `damagepersecond`<br/>
    `Attack()`<br/>
`}`<br/>
`ArcherTower.TakeDamage()`