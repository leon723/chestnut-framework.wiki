# Welcome to the Cheatnut Framework wiki!

I build this framework for my PHP practice.

## Install

Install with composer

    composer required "yound912/cheatnut:dev-master"

Create index.php in your project with:

    <?php
    require_once "../vendor/autoload.php";

    $app = new Cheatnut\Core\Application();
    
    Route::get('/', function() {
        echo "hello world";
    });
    
    Route::get('/:name', function($name) {
        echo "hello $name";
    });

    $app->run();