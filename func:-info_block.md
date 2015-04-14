
-

# Purpose

make info block content

# Use

`HtmlHelpers::info_block( $options )`

# Option

    $toption = array(
      'type' => 'a' ,         // type      [optional] value : "a", "b", "c", "d"
      'lists' => array(
        array(
          'icon' => '' ,      // url icon  [required]
          'title' => '' ,     //           [required]
          'content' => '' ,   //           [required]
        ),
      ),
    );


# Example

    HtmlHelpers::info_banner( array(
      'title' => 'Our Mission' ,
      'type' => 'light' ,
      'content' => 'Fusce sodales, dui eget tristique 
                    aliquet, ligula magna dapibus augue, in 
                    ultricies quam tortor ac lectus. ' ,
      'icon' => 'fa fa-star circle-b color-dark ' ,
    ) ) 


# Image

-

# Link

-

