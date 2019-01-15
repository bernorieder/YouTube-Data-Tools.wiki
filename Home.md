### YouTube Data Tools

YouTube Data Tools is a collection of simple tools for extracting data from the YouTube platform via the [YouTube API v3](https://developers.google.com/youtube/v3/).

### Credits

YTDT is written and maintained by [Bernhard Rieder](http://rieder.polsys.net), Associate Professor in [Media Studies](http://mediastudies.nl) at the [University of Amsterdam](http://uva.nl) and researcher with the [Digital Methods Initiative](https://www.digitalmethods.net).

### Installation

You do not have to install this software to use it. There is a running version [here](https://tools.digitalmethods.net/netvizz/youtube/). But if you want your own installation:

* Go to the [Google API Console](https://code.google.com/apis/console) and create an API key (APIs & auth => credentials => create new key => server key, leave IP list empty).
* Rename config_sample.php to config.php and paste the API key into the appropriate place.
* Copy all of the files into folder on your web server (needs to be able to execute PHP) and create a folder called "data" that the script can write to. That's it.

If this does not work, please contact your institution's tech support for help and not the author.

### Automatization

For some research projects, it may be interesting to automate requests at regular intervals (check [this paper](https://journals.sagepub.com/doi/abs/10.1177/1354856517736982) for an example). Two modules can currently be called through the command line (others will follow): video list and video network. If you install YTDT on your server, you can call them like this:

`$ php mod_videos_list.php rankby=relevance mode=search iterations=6 query=yourquery filename=yourfilename`

`$ php mod_videos_net.php rankby=relevance mode=search iterations=2 crawldepth=1 query=yourquery filename=yourfilename`

This way, you can call the scripts via normal cron on *nix systems.