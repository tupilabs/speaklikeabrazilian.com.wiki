### Building

SLBR is built with [Laravel](http://laravel.com/) in PHP. In order to build it you will have to first [fork and clone](https://help.github.com/articles/fork-a-repo) our repository. You will also need the following tools installed:

- PHP 5.4+
- MCrypt extension installed
- Composer for dependency management

The first thing you'll need is run <code>composer install</code> to download the dependencies and touch the file app/database/production.sqlite. This latter command will create an empty file that will be used as database during development. Finally you can populate the database.

<pre>php artisan migrate</pre>

You can also include some sample data.

<pre>php artisan db:seed</pre>

And finally start the application.

<pre>php artisan serve</pre>

Voilà, enter http://localhost:8000 in your browser and start hacking SLBR.

### Translating SLBR to a new language

SLBR relies on a few configurations in order to support a new language. The <code>app/config/app.php</code> has a list of supported languages in the entry <em>languages</em>. You'll have to add a flag to public/themes/default/assets/img/flags and add it to the header (<code>public/themes/default/partials/header.twig.php).

The last step is copy the messages file from <code>app/lang/en/messages.php</code> to <code>app/lang/$lang/messages.php</code>, and translate it.