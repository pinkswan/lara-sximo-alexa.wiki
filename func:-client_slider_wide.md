
![client slider wide a](http://2.bp.blogspot.com/-D-mtSGE5Omg/VStqyOR3B7I/AAAAAAAAAFw/GmIYhcedsFE/s1600/client_slider-a.jpg)

# Purpose

to make footer client slider

# Use

`HtmlHelpers::client_slide_wide( $option )`

# Option

    $option = array(
      'type' => 'a' ,                // type       [optional] value : "a" , "b"
      'id' => 'clients-flexslider' , // id         [optional]
      'headline' => '' ,             //            [optional]
      'img_class' => 'bw gray ' ,    //            [optional]
      'lists' => array(
        array(
          'image' => '' ,            // url img    [required]
          'link' => '' ,             // url link   [required]
        ),
      ),
    );


# Example

    HtmlHelpers::client_slider_wide( array(
      'headline' => HtmlHelpers::headline_center( array(
        'title' => 'Satisfied Client' ,
        'content' => 'Nam id massa ornare nulla vulputate interdum vel a 
                     tellus. Mauris sed porttitor lorem. Ut sodales dolor et 
                     mauris dignissim euismod. Aenean nibh sapien, sodales vel 
                     ullamcorper sit amet, volutpat in orci. Nulla at adipiscing dui.' ,
      )),
      'type' => 'a',
      'lists' => array(
        array(
          'image' => asset('sximo/pages/clients/hp.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/igneus.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/vadafone.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/jaguar.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/shell.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/natural.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/aztec.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/getapp.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/cisco.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/everyday.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/cocacola.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/spinworkx.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/ea-canada.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/emirates.png') ,
          'link' => '#' ,
        ),
        array(
          'image' => asset('sximo/pages/clients/general-electric.png') ,
          'link' => '#' ,
        ),
      ) ,
    )) 


# Image

**client_slider_wide "a"**

![client slider wide a](http://2.bp.blogspot.com/-D-mtSGE5Omg/VStqyOR3B7I/AAAAAAAAAFw/GmIYhcedsFE/s1600/client_slider-a.jpg)

**client_slider_wide "b"**

![client slider wide b](http://4.bp.blogspot.com/-yGjAbU7glJ8/VStqyBPVTaI/AAAAAAAAAFs/--5Yf798fmY/s1600/client_slider-b.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.co.uk/2015/04/func-clientsliderwide.html)


