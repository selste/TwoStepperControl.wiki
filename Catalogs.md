## Provided catalogs

TwoStepperControl provides an number of catalogs, these are located in the directory [Catalogs](https://github.com/selste/TwoStepperControl/tree/master/Catalogs):

| File     | Information |
| -------- | ----------- |
| Abell.tsc | [Abell catalogue](https://en.wikipedia.org/wiki/Abell_catalogue) (Wikipedia entry) |
| Arp.tsc | [Atlas of Peculiar Galaxies](https://en.wikipedia.org/wiki/Atlas_of_Peculiar_Galaxies) (Wikipedia entry) |
| Barnard.tsc | [Barnard Catalogue](https://en.wikipedia.org/wiki/Barnard_Catalogue) (Wikipedia entry) |
| BrightStars.tsc | |
| Caldwell.tsc | |
| Herschel2500.tsc | |
| Herschel400.tsc | |
| Hickson.tsc | |
| IC.tsc | |
| LyndsBrightNebulae.tsc | |
| LyndsDarkNebulae.tsc | |
| Messier.tsc | |
| NGC.tsc | |
| Shakbazian.tsc | |
| Sharpless.tsc | |
| YaleBrightStarsSAO.tsc | |

## Custom catalog files

In the working directory, a folder "Catalogs" is found; one can design a custom catalog using a spreadsheet program. The files are to be saved as .csv files but need to be renamed to the ending .tsc afterwards and put in the "Catalogs" folder. The format is rather simple:

Number of entries in the first cell of the first row.
Epoch in the first cell of the second row.
Constellation, Object name, RA hour, RA minute, RA second, sign of the declination, declination degrees, declination minutes, declination seconds.
Example (start of the Messier list):
110,,,,,,,,

2000,,,,,,,,

Taurus,Messier 1,5,34,30,+,22,1,0

Aquarius,Messier 2,21,33,30,-,0,49,0

and so on...