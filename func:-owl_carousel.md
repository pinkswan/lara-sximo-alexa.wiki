
![carousel a](http://2.bp.blogspot.com/-s4IJ5Y7K8uA/VSzVLHi31WI/AAAAAAAAAKY/WGza26vn2d4/s1600/owl_carousel-a.jpg)

# Purpose

create owl carousel

# Use

`HtmlHelpers::owl_carousel( $options )`

# Option

    $toption = array(
      'type' => 'a' ,       // type      [required] value : "a", "b", "d"
      'autoplay' => '' ,    //           [optional - boolean]
      'title' => '' ,       //           [optional]
      'content' => '' ,     //           [optional]
      'navigation' => '1' ,
      'lists' => array(
        array(
          'title' => '' ,   //           [required]
          'image' => '' ,   //           [required]
          'content' => '' , //           [required]
        ),
      ),
    );


# Example

    HtmlHelpers::owl_carousel( array(
      'type' => 'a' ,
      'title' => 'Popular Item' ,
      'lists' => array(
        array(
          'image' => asset('sximo/pages/images/maina4.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina5.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina7.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina8.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina9.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina10.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
        array(
          'image' => asset('sximo/pages/images/maina11.jpg') ,
          'title' => 'Nulla facilisi' ,
          'content' => 'Praesent in congue augue. Suspendisse faucibus nisl 
                        ac arcu adipiscing lobortis.' ,
        ),
      ),
    ) ) 


# Image

**owl_carousel type "a"**

![owl carousel a](http://2.bp.blogspot.com/-s4IJ5Y7K8uA/VSzVLHi31WI/AAAAAAAAAKY/WGza26vn2d4/s1600/owl_carousel-a.jpg)

**owl_carousel type "b"** 

![owl carousel a](http://3.bp.blogspot.com/-ifmUsAhhNis/VSzVR8CLO1I/AAAAAAAAAKg/DTejTv8c1Go/s1600/owl_carousel-b.jpg)

**owl_carousel type "d"**

![owl carousel a](http://4.bp.blogspot.com/-45L-FMYEAmU/VSzVWyJYq-I/AAAAAAAAAKo/IfZeaBmwnag/s1600/owl_carousel-d.jpg)


# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-owlcarousel.html)
