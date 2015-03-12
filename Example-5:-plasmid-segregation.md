**0. Instruction note.** 

The model we will use in this example is 'ex5_colonySector.py' which is already available in /cellmodeller/Examples folder. However, we will show you how to create this file by modifying from our first example (ex1_simpleGrowth.py) and introduce you along the way to additional CellModeller functionalities. This model simulates the system in which an initial cell has two types of incompatible plasmids. As the colony grows, each cell ends up with only one type of plasmid or the other, creating sectoring pattern as presented in [Rudge et al 2013](http://blogs.scientificamerican.com/WSS/post.php?blog=23&post=1085)paper. 

**1. Specify initial plasmid population**

Here, we have two plasmid types, 'a' and 'b'. The initial cell has 3 plasmids of each type. To implement this, add the following under 'init(cell)' section

    cell.n_a = 3
    cell.n_b = 3
