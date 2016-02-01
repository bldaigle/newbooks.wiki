1. In LibGuides, within the box where you want to add the new books slider, click the Add/Order button and select Rich Text/HTML.
2. Click the Source button.
3. Paste in the code snippet below, making sure to add the URL for your Sierra RSS feed. For example, if your feed URL is http://consort.library.denison.edu/feeds/owunewbooks.xml, then the line below that begins with `getNewBooks` would read `getNewBooks("http://consort.library.denison.edu/feeds/owunewbooks.xml", "#newbooks");`

Here's the full snippet.

	<div id="newbooks"></div>

	<script type="text/javascript">
		$(document).ready(function() {

			// Load new books from the Sierra RSS feed and put them into the 'newbooks' container.
			getNewBooks("ENTER YOUR SIERRA RSS FEED URL HERE BETWEEN QUOTES", "#newbooks");

		    // Append stylesheet for the slider
		    $('head').append('<link rel="stylesheet" type="text/css" href="http://bendaigle.ohio5.org/dev/newbooks/css/lightslider.css" />');
	    });
	</script>

	<script type="text/javascript" language="javascript" src="http://bendaigle.ohio5.org/dev/newbooks/js/getNewBooks.js"></script>
	<script type="text/javascript" language="javascript" src="http://bendaigle.ohio5.org/dev/newbooks/js/lightslider.js"></script>

**NOTE:** As of January 2016, you will notice that after saving the new box, you will not see the widget while logged in as an admin. However, if you preview the guide, you will see the functioning widget. I believe this is due to a conflict between a script on the admin page with one of the scripts in the widget.

If you want to add [multiple sliders to the same page](http://libguides.owu.edu/newbooks), create a new content box in the guide and just change `newbooks` to something else like `newbooks2` each time you paste this snippet (note that there are two places where you need to change this. One is in the `<div>` tag at the top. The other is within the getNewBooks function call). Each slider needs to have a unique container name. So if I wanted to add another feed to the same page, the beginning of the snippet would change to this:

	<div id="**newbooks2**"></div>

	<script type="text/javascript">
		$(document).ready(function() {

			// Load new books from the Sierra RSS feed and put them into the 'newbooks2' container.
			getNewBooks("<ENTER YOUR SIERRA RSS FEED URL HERE BETWEEN QUOTES>", "**#newbooks2**");
			...
			... // Followed by the rest of the snippet.

