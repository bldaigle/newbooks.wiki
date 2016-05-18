1. In LibGuides, within the box where you want to add the new books slider, click the Add/Order button and select Media/Widget.
2. Give the widget a name you'll be able to recognize if you ever want to re-use the widget on another guide.
3. In the Embed Code field, paste in the code snippet below, making sure to add the URL for your Sierra RSS feed. For example, if your feed URL is http://consort.library.denison.edu/feeds/owunewbooks.xml, then the line below that begins with `getNewBooks` would read `getNewBooks("http://consort.library.denison.edu/feeds/owunewbooks.xml", "#newbooks");`

Here's the full snippet.

	<div id="newbooks"></div>

	<script type="text/javascript">
		$(document).ready(function() {

			// Load new books from the Sierra RSS feed and put them into the 'newbooks' container.
			getNewBooks("ENTER YOUR SIERRA RSS FEED URL HERE BETWEEN QUOTES", "#newbooks");

		    // Append stylesheet for the slider
		    $('head').append('<link rel="stylesheet" type="text/css" href="https://bendaigle.ohio5.org/dev/newbooks/css/lightslider.css" />');
	    });
	</script>

	<script type="text/javascript" language="javascript" src="https://bendaigle.ohio5.org/dev/newbooks/js/getNewBooks.js"></script>
	<script type="text/javascript" language="javascript" src="https://bendaigle.ohio5.org/dev/newbooks/js/lightslider.js"></script>

**NOTE:** After saving the new box, you will not see the widget immediately. You will need to refresh the page or preview the guide to see the widget. 

If you want to add [multiple sliders to the same page](http://libguides.owu.edu/newbooks), create a new content box in the guide and just change `newbooks` to something else like `newbooks2` each time you paste this snippet (note that there are two places where you need to change this. One is in the `<div>` tag at the top. The other is within the getNewBooks function call). Each slider needs to have a unique container name. So if I wanted to add another feed to the same page, the beginning of the snippet would change to this:

	<div id="newbooks2"></div>

	<script type="text/javascript">
		$(document).ready(function() {

			// Load new books from the Sierra RSS feed and put them into the 'newbooks2' container.
			getNewBooks("<ENTER YOUR SIERRA RSS FEED URL HERE BETWEEN QUOTES>", "#newbooks2");
			...
			... // Followed by the rest of the snippet.

