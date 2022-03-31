# Design och Utveckling
* Koden utvecklas i C/C++ med ramverket [https://www.mingw-w64.org/](https://www.mingw-w64.org/).
* Alla programfiler i projektet ska skrivas på engelska. 
* Varje metod ska kommenteras med ett block.  
* Projektets github har följande struktur, en "master" gren, en "pre-master" gren och n antal "task" grenar. 
* I varje "task" gren utvecklas strikt det som gruppen kommit överens om. Den nya implementationen testas innan den slås ihop med "pre-master" grenen.
* I "pre-master" grenen testas den nya implementationen i sin helhet innan den slås ihop med "master" grenen.
* "master" grenen är en körbar version av projektet. Det förväntas att master grenen uppdateras varje/varannan vecka. 

# Namn konventioner
* .c och .h filer: Det första tecknet i namnet ska vara en bokstav och alla tecken ska vara små bokstäver och siffror, `mips.c`, `connecttowifi24.c`.
* Konstanter och macros i CAPS, `BUFFER_SIZE`.
* Funktioner på klassiskt c vis, `this_is_a_function()`.
* Pointers med små bokstäver, `*foo`.
* Globala variabler med litet g framför, `g_counter`, `g_global`. 
* Funktioner som inte bör kallas direkt, eller har oklara användsningsområden, `_destroy_file()`. 

 

