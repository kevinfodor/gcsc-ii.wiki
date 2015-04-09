# I like it, but I am not electrically inclined and would like something already made that I can just plug in and it works. #

No problem. I sometimes have some built up boards laying around. I have begun selling them here: http://www.circuitlava.com/shop/blue-frog-projects.html check'em out.
If I am out of stock, just send me a note!

# I like it, where can I get a PCB? #

To order a board, the best single piece way use to be [BatchPCB.com](http://batchpcb.com/). However they have now moved to OSHPark, which is just as awesome. You can follow the link here:
http://oshpark.com/shared_projects/Tdnp2KgE

The only problem with this route is the board itself is about $22.90 but you get 3 boards for that price (so about $7.64 ea). They also offer FREE shipping.

Now I went the route to go through another company called [iTeadStudios](http://imall.iteadstudio.com/open-pcb/pcb-prototyping/im120418002.html). The link is here;

http://imall.iteadstudio.com/open-pcb/pcb-prototyping/im120418002.html

I sent them the Gerber files and they made me 10 boards for $22 including shipping. Not bad. But it is a little more complicated to order. At $2.20 a piece that isn't so bad. Or you can look at it like this; I can buy one board for $22 and get 9 free. :)

Either service takes 2-3 weeks.

# I like it, where can I get the parts? #

You can use the Mouser Project Manager link to get a complete BOM of all the parts and directly order from the by using this link: http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=60ae68e355

# I need a simple cable harness for this. Where can I get the connectors for it? #

Easy, use Mouser.com: http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=410f6a5026

# I have a Rev.A board and need to order the PCB and parts for this. #

PCB can be ordered through BatchPCB.com: http://www.batchpcb.com/product_info.php?products_id=77474&check=bb73cb13b56aeb35df40deaf9bff36a2

Parts again are available from Mouser.com: http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=a9b80fa5fc

# I want to modify the behavior, specifically the on/off flash timing or bell strike time. #

Easy! Just take a look at the [gcsc\_ii.h](http://code.google.com/p/gcsc-ii/source/browse/code/common/gcsc_ii.h) file.In there you will find something like this;


`// Timeout definitions`

`#define EXPIRED (0)`

`#define DEBOUNCE_TIMEOUT_USEC		(200000) // 200 msec = 0.2 sec`

`#define LAMP_TIMEOUT_USEC		(700000) // 700 msec = 0.7 sec`

`#define ACTIVE_TIMEOUT_USEC		(30000000) // 30 sec`

`#define LONG_PRESS_TIMEOUT_USEC	(1500000) // 1.5 sec`


Just modify it how you like, recompile and re-flash.

# I have the PCB and parts and would like to build one, but need some guidance. #

No problem. I have posted a [Make:Projects guide](http://makezine.com/projects/railroad-grade-crossing-signal-controller/). Please checkout that link, otherwise e-mail me with any questions or issues you might have.

# Can I hack, modify, abuse and otherwise manipulate this thing? #

Sure, no problems. If it works well for you tell them Kevin helped you out. If it doesn't work tell them Bob wishes you the best luck and apologizes for the trouble!