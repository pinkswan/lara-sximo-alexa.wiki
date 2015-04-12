![carousel a](http://3.bp.blogspot.com/-rnkgHidk4ug/VSp1AQ7GNgI/AAAAAAAAAE0/1GL1cdlLq6A/s1600/carousel-a.jpg)

## Purpose

to make bootstrap carousel

## Use

`HtmlHelpers::carousel( $option )`

## Option

    $option = array(
      'type' => 'a' ,       // type    [optional] value : "a" , "b" , "c"
      'id' => '' ,          // id      [required]
      'indicators' => 1 ,   // show    [optional]
      'inner_css' => '' ,   
      'wrap_css' => '' ,               
      'lists' => array(
        array(
          'image' => '' ,   // url     [required]
          'content' => '' , // caption [required]
        ),
      ) ,
    );


## Example

    HtmlHelpers::carousel( array(
      'id' => 'my-carousel' ,
      'type' => 'a' ,
      'inner_css' => 'magazine',
      'lists' => array(
        array(
          'image' => asset('sximo/pages/images/maina3.jpg') ,
          'content' => 'Mauris dui tellus, rhoncus id venenatis 
                        id, porta eu metus. ' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina4.jpg') ,
          'content' => 'Mauris dui tellus, rhoncus id venenatis 
                        id, porta eu metus. ' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina5.jpg') ,
          'content' => 'Mauris dui tellus, rhoncus id venenatis 
                        id, porta eu metus. ' ,
        ),
      ),
    ) ) 


## Image

**Carousel "a"**

![carousel a](http://3.bp.blogspot.com/-rnkgHidk4ug/VSp1AQ7GNgI/AAAAAAAAAE0/1GL1cdlLq6A/s1600/carousel-a.jpg)


**Carousel "b"**

![carousel b](http://4.bp.blogspot.com/-2WYr9hM-6Mo/VSp0-yOXtyI/AAAAAAAAAEo/oiCUyOsetL8/s1600/carousel-b.jpg)


**Carousel "c"**

![carousel c](http://1.bp.blogspot.com/-7qJthytZ954/VSp1ADvVA8I/AAAAAAAAAEw/wNpHmoSy-HM/s1600/carousel-c.jpg)


## Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-carousel.html)


