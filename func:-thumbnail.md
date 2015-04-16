
-

# Purpose

make thumbnail

# Use

`HtmlHelpers::thumbnail( $options )`

# Option

    $option = array(
      'columns' => '' ,         //          [optional]
      'type' => '' ,            //          [optional] 
      'readmore' => 1 ,
      'lists' => array(
        array(
          'title' => '' ,       //          [required]
          'tags' => array(      //          [optional]
            array(
              'title' => '' ,   //          [required*]
              'url' => '' ,     //          [required*]
            ),
          ) ,
          'image' => '' ,       //          [required]
          'link' => '' ,        //          [required**]
          'content' => '' ,     //          [optional]
        ),
      ) ,
    );

## Type

- **zoomer** with zoom on click
- **kenburn** 
- **fullwidth**
- **zoomer-image**


# Example

    HtmlHelpers::thumbnail( array(
      'lists' => array(
        array(
          'title' => 'Business Opportunities' ,
          'image' => asset('sximo/pages/images/maina1.jpg') ,
          'content' => 'Morbi dapibus elit lacus. Proin rhoncus 
                        laoreet lectus, eu vulputate diam 
                        venenatis eu. Donec ut placerat risus. 
                        Quisque in tortor eros, non feugiat dui. ' ,
          'link' => '#' ,
        ),
        array(
          'title' => 'Engage Customers With Alexa' ,
          'image' => asset('sximo/pages/images/maina4.jpg') ,
          'content' => 'Morbi dapibus elit lacus. Proin rhoncus 
                        laoreet lectus, eu vulputate diam 
                        venenatis eu. Donec ut placerat risus. 
                        Quisque in tortor eros, non feugiat dui. ' ,
          'link' => '#' ,
        ),
        array(
          'title' => 'Empower People, HCM' ,
          'image' => asset('sximo/pages/images/maina11.jpg') ,
          'content' => 'Morbi dapibus elit lacus. Proin rhoncus 
                        laoreet lectus, eu vulputate diam 
                        venenatis eu. Donec ut placerat risus. 
                        Quisque in tortor eros, non feugiat dui. ' ,
          'link' => '#' ,
        ),
      ),
    ) ) 

# Image

-

# Link

-

