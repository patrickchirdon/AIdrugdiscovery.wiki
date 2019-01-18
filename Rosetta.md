https://www.rosettacommons.org/
http://rosie.rosettacommons.org/
note- there is a fee for commercial users

http://www.meilerlab.org/index.php/rosetta-tutorials

https://en.wikipedia.org/wiki/Rosetta@home

I provided a protein ligand docking shell script that you can run Rosetta from.  Please note that the full 60GB package of Rosetta needs to be downloaded to a cloud of your choosing.  I also provided a docking script.  The only lines that need to be edited are the lines that contain directories in the .sh script and the line of the dock.xml file which specifies the coordinates of pocket for the protein of interest (search for move from).  The coordinates of various binding pockets can be found using servers such as-- 

http://fpocket.sourceforge.net/
(note you must use pymol to find the x,y,z coordinates once fpocket highlights the pockets)

http://www.scfbio-iitd.res.in/dock/ActiveSite.jsp


http://altair.sci.hokudai.ac.jp/g6/service/pocasa/


