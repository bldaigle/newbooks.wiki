First, you'll need to add links to the following scripts and styles to your page:

	<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>		
	<script type="text/javascript" language="javascript" src="js/lightslider.js"></script>
	<script type="text/javascript" language="javascript" src="js/getNewBooks.js"></script>
	<link rel="stylesheet" type="text/css" href="css/lightslider.css" />

Then, you need to create add the following HTML div wherever you want to put the slider on your page:

	<div id="newbooks"></div>

Finally, you'll need to call the getNewBooks function in a script block at the bottom of your page:

	<script type="text/javascript">
		$(document).ready(function() {

			getNewBooks("ENTER YOUR SIERRA RSS FEED URL HERE BETWEEN QUOTES", "#newbooks"); 

		});
	</script>