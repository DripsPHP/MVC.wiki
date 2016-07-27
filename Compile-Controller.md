Der CompileController ist dafür zuständig Dateien einer Zielsprache in Dateien einer Quellsprache zu übersetzen und auszuliefern. (selbstständlich mit Caching)

Um den Controller verwenden zu können muss lediglich eine Klasse angelegt werden, die von der Klasse `Drips\MVC\CompileController` erbt. Anschließend muss der Controller noch entsprechend konfiguriert werden. Hierfür können folgende Klassenattribute gesetzt werden:

```php
<?php

use Drips\MVC\CompileController;

class MyCompileController extends CompileController
{
    // Legt das Verzeichnis fest, indem sich die Quelldateien befinden
    protected $source_directory;
    // Legt das Verzeichnis fest, wo die übersetzten Dateien abgelegt werden sollen (Cache-Verzeichnis!)
    protected $target_directory = "tmp/compile";
    // Legt die Dateiendung der Dateien im $source_directory fest
    protected $file_extension;
    // Legt den (HTTP-)Response-Type (MIME) fest
    protected $response_type;
    // Legt fest ob Caching aktiviert werden soll, oder nicht
    protected $caching = false;
}
```