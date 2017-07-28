> **> **<?php 

	for ($i=9; $i <= 9; $i--) { 
		for ($x=9; $x <= 9 ; $x--) { 
			if ($i <= 0) {
				break;
			}
			elseif ($x <=0) {
				break;
			}
			echo "$i x $x =".$i*$x."<br>";
		}
		echo "<br >";
	}
 ?>