Status = 

var color = switch(true(),
    [Percent Delivered] < .5, "#EB895F",
    "#9071CE")

var start_String = "data:image/svg+xml;utf81,"
var svg_full =  "<svg width='500' height='200' viewBox='0 10 750 100' fill='none' xmlns='http://www.w3.org/2000/svg'>
<rect x='30' y='32' width='"& 660 * [Percent Delivered] &"' height='80' rx='5' fill='"& color &"'/>
<rect x='5' y='10' width='710' height='130' rx='10' stroke='#777171' stroke-width='10'/>
</svg>"


return start_String & svg_full

//
//<img width="80" alt="2025-06-19_23-26-15" src="https://github.com/user-attachments/assets/a4a81625-c1fc-4b79-86f8-f76f96e75c07" />




//![na](C:\Users\lyon1\OneDrive\Save All To USB\Documents\Snagit\2025-06-19_23-26-15.snagx)