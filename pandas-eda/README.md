## You Better Check Out this Dataset!

The dataset I wanted to use was the one about library checkouts. I thought it would be interesting to compare the checkout year for each book against the release year. I hoped this would show me data about new releases being checked out quicker, or older books if their checkouts were consistent over time. The immediate issue I ran into, is that the reason this dataset is over 350,000 items long is becuase it takes each novel from the top 500 book list and lists it out each time it gets checked out. It keeps track of the month and year, and both together, though not the day.

I also realized the top_500_title and the title were different. For each new day an item was checked out (wether that be an book, ebook, or audiobook) no matter what version is was under 'title' it would get a new entry. If if were checked out multiple times that day it would get a higher number. 

Another issue I ran into was that the dataset is too big. I kept running into limiters when I tried to construct the graph. I ended up trying to not letting there be max rows but it was taking too long to run so I ended up changing it to limit the number of rows. This does make my representation less accurate but it gives a good idea.

This made it very tricky to execute my orignal question. After working around some of the roadblocks I decided to make the tooltip part of the graph coding it as an audiobook, ebook, or book.

I thought this was an interesting dataset but quite difficult to interpret.