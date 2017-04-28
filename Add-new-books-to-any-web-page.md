First, add the necessary scripts and styles to your page:

	<script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>		
	<script type="text/javascript" language="javascript" src="https://bendaigle.ohio5.org/dev/newbooks/js/lightslider.js"></script>
	<script type="text/javascript" language="javascript" src="https://bendaigle.ohio5.org/dev/newbooks/js/getNewBooks.js"></script>
	<link rel="stylesheet" type="text/css" href="https://bendaigle.ohio5.org/dev/newbooks/css/lightslider.css" />

Then, create the following HTML div wherever you want to put the slider on your page:

	<div id="newbooks"></div>

Finally, call the getNewBooks function in a script block at the bottom of your page:

	<script type="text/javascript">
		$(document).ready(function() {

			getNewBooks("ENTER YOUR SIERRA RSS FEED URL HERE BETWEEN QUOTES", "#newbooks"); 

		});
	</script>