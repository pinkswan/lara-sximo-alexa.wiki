
![info banner light](http://2.bp.blogspot.com/-TVTbc-4sNXc/VSyi8wpN09I/AAAAAAAAAJE/bGvCD8Pu5q8/s1600/info_banner-light.jpg)

# Purpose

make info banner content block

# Use

`HtmlHelpers::info_banner( $options )`

# Option

    $option = array(
      'title' => '' ,      // title          [required]
      'content' => '' ,    // content        [required]
      'type' => 'dark' ,   // style          [required] value : "dark" , "light"
      'icon' => '' ,       //                [required]
    );


# Example

    HtmlHelpers::info_banner( array(
      'title' => 'Our Mission' ,
      'type' => 'light' ,
      'content' => 'Fusce sodales, dui eget tristique aliquet, 
                    ligula magna dapibus augue, in ultricies quam 
                    tortor ac lectus. ' ,
      'icon' => 'fa fa-star circle-b color-dark ' ,
    ) ) 


# Image

**info banner type "dark"**

![info banner dark](http://3.bp.blogspot.com/-EnzMyw3RgTU/VSyi73-icvI/AAAAAAAAAI8/8Sj9pM-RMzw/s1600/info_banner-dark.jpg)

**info banner type "light"**

![info banner light](http://2.bp.blogspot.com/-TVTbc-4sNXc/VSyi8wpN09I/AAAAAAAAAJE/bGvCD8Pu5q8/s1600/info_banner-light.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-infobanner.html)

