## PHP version map

| CS Sniffer version | branch | PHP min |
| --- | --- | --- |
|0.x | master | PHP 5.6 |
|1.x (planned) | develop | PHP 7.2 |

## TODOS

* `empty($var) === true` => `empty($var)`
* `isset($var) === false` => `!isset($var)`

* Add trailing comma in array list

* list(, , , , $x) - 1 space for empty list element

* Always operator at beginning of line:
```
$a = 'b' .
	$c;
// to
$a = 'b'
	. $c;
```

* Make all sniffers except for "toTabs" ones indentation agnostic, they should work with both indentation chars (single tab vs 4 spaces) They detect the indentation to be used by the existing ones around the line that needs fixing.