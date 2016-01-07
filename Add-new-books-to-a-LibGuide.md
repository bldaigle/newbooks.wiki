1. In LibGuides, within the box where you want to add the new books slider, click the Add/Order button and select Rich Text/HTML.
2. Click the Source button.
3. Paste in the code snippet below, making sure to add the URL for your Sierra RSS feed. For example, if your URL is http://consort.library.denison.edu/feeds/owunewbooks.xml, then the line below that reads `var url = ''` would like like this:

`var url = 'http://consort.library.denison.edu/feeds/owunewbooks.xml';`

Here's the full snippet.

	<div id="newbooks"></div>

	<script type="text/javascript">
	$(document).ready(function() {
		
		var url = ''; // Add the URL for the Sierra RSS feed here between the quotes
		
		var container = '#newbooks';
		
		var getItems = 
			$.ajax({
		    	url: document.location.protocol + '//query.yahooapis.com/v1/public/yql?q=select%20*%20from%20xml%20where%20url%3D\'' + encodeURIComponent(url) + '\'&format=json&diagnostics=true&env=store%3A%2F%2Fdatatables.org%2Falltableswithkeys&callback=',
		    	beforeSend: function() {
		      		$(container).html('<div class="loading"><img srce="http://bendaigle.ohio5.org/dev/newbooks/img/loader.gif" /></div>');
		    	},
		    	dataType: 'json',
		    	success: function(data) {
		      		$.each(data.query.results.rss.channel.item, function(key, value){
		      			var covers = value.description;
		      			var catalogLink = value.link;
		      			var bookTitle = value.title;
		      			var shortTitle = $.trim(bookTitle).substring(0, 75) + '...';
		      			var defaultCover = '<img src="http://bendaigle.ohio5.org/dev/newbooks/img/book-icon.png" />'
		      			var thehtml = '<div class="coverArt"><a href='+catalogLink+'>'+defaultCover+'</a><div class="bookTitle"><a href="'+catalogLink+'">'+shortTitle+'</a></div>'+covers+'</div>';
		        		$(container).append(thehtml);
		      		});
		    	},
		    	error: function() {
		      		$(container).html('<p>Oops! Try that again in a few moments.</p>');
		    	}
		  	});

		getItems.done(function(){
			$(container).lightSlider({
				pager: false,
			});
		});

		$('head').append('<link rel="stylesheet" type="text/css" href="http://bendaigle.ohio5.org/dev/newbooks/css/lightslider.css" />');
	});
	</script>

	<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>		
	<script type="text/javascript" language="javascript" src="http://bendaigle.ohio5.org/dev/newbooks/js/lightslider.js"></script>