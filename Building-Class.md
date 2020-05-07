PSEUDOCODE:

abstract class Building{

	const timeToConstruct
    	health
    	max health
    	defense stat
    	max defense stat
    	Mesh buildingMesh
    	TakeDamage()
}

class CityHall : Building{
	//hire workers of different kinds. Starts out with most basic workers (as you level up, unlock new workers??)
	

}

class Barracks : Building{
	//train offensive units
	
	listOfUnits			//list of types of units you can train
	max units 			//the amount of units that you can train at a time 
	timer				//the amount of time to train the max units
	Hire() 			//trains units by instancing specific unit that was selected from UI
	
}

class Farm : Building{
}




class OffensiveBuilding : Building{
    attack stat
    damagepersecond
    Attack()
}
