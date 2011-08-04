# Simple example usage
	<?php 
		include '../src/class.seostats.php';

		try 
		{
			$url = new SEOstats($_GET['url']);
			$url->print_array('Google','json');

		} 
		catch (SEOstatsException $e) 
		{
			die($e->getMessage());
		}
	?>

More example files can be found in the folder ./examples 