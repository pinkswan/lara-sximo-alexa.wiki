![check list](http://2.bp.blogspot.com/-_G3jTF4JpdQ/VSp9RX4FCzI/AAAAAAAAAFI/9yOknX9fjJo/s1600/check_list.jpg)

## Purpose

to write check list with font awesome icon

## Use

`HtmlHelpers::check_list( $option )`


## Option

    $option = array(
      'icon' => 'fa fa-check ' ,    // icon      [optional]
      'color' => 'color-default' ,  // css color [optional]
      'list' => array(''),          //           [required]
    );



## Example

    HtmlHelpers::check_list( array(
      'lists' => array(
        'Vestibulum porta felis ut dui',
        'Commodo imperdiet',
        'Morbi volutpat nisl id ',
        'Metus scelerisque rhoncus', 
        'Fusce nibh diam', 
      ),
    )) 


## Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-checklist.html)

