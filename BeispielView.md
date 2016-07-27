Beispiel: Abfragen von News

```php
<?php

namespace widgets;

use Drips\MVC\IWidget;

class News implements IWidget
{
    public function exec($params, $view){
        $view->assign('news', array("1. Newseintrag", "2. Newseintrag", "3. Newseintrag"));
        return $view->display(__DIR__.'/News.tpl');
    }
}
```

```html
<h3>News</h3>
{foreach $news as $new}
    <p>{$new}</p>
{foreachelse}
    <p>Es sind keine Newseinträge vorhanden</p>
{/foreach}
```

Anschließend kann das Widget im jeweiligen Template wie folgt aufgerufen werden:

```
{widget name="widgets\News"}
```