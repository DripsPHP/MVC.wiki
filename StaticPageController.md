Der StaticPageController ist dafür zuständig statische Seiten auszuliefern. Dazu zählen beispielsweise das Impressum, eine Startseite oder ähnliches.

Um den Controller verwenden zu können muss lediglich eine Klasse angelegt werden, die von der Klasse `Drips\MVC\StaticPageController` erbt. Anschließend muss der Controller noch entsprechend konfiguriert werden. Hierfür können folgende Klassenattribute gesetzt werden:

```php
<?php

use Drips\MVC\StaticPageController;

class MyStaticPageController extends StaticPageController
{
    // Legt das Verzeichnis fest, indem sich die Dateien befinden
    protected $source_directory;
    // Legt die Dateiendung der Dateien fest
    protected $file_extension = "tpl";
    // Legt den (HTTP-)Response-Type (MIME) fest
    protected $response_type = "text/html";
}
```