**A log of depreciated features and estimated times when they'll be fully removed.**

Features that are depreciated are no longer fully supported. To give time for pack developers to migrate their code to newer features, depreciated features will be kept for some time after they've lost support if possible. The estimated time when features will be removed is listed below.

## Unsupported

* Legacy function names
* Passing arguments to transformation functions via movement functions.

## To Be Removed

* Everything contained within the files `basewall.lua`, `polywall.lua`, `arcwall.lua`, and `mock.lua`.
  * Support expires on 12/31/2022.
* The function `chresult` contained in the Vertex and QuadVertex classes.
  * Support expires on 12/31/2023
* The functions `step`, `arrange`, `update`, `draw`, `tint`, and `shade` contained in the PolyWall and MockPlayer classes.
  * Support expires on 12/31/2023

## Removed