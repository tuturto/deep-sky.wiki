Planet page gives quick overview of a planet. Information show is based on reports your faction has gathered and maybe therefore be incorrect, incomplete or out of date. This is true to even planets of your own faction, although there general information is usually correct.

[[img/planet.png]]

## Database

Known details of the planet are stored in PlanetReport, PlanetPopulationReport and BuildingReport tables.

## API

End points used to handle planet information:

* /api/planet
* /api/planet/#PlanetId 
* /api/planet/#PlanetId/buildings
* /api/planet/#PlanetId/population

End points concerning construction of buildings on the planet:

* /api/construction/buildings 
* /api/construction/planet/#PlanetId 
* /api/construction/building
* /api/construction/building/#BuildingConstructionId