
-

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

-

# Link

-

