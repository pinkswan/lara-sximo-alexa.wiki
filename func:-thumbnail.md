
![thumb c](http://2.bp.blogspot.com/-cWdLJki04Ik/VS_qKXTIakI/AAAAAAAAAOg/MhArQX37ZNQ/s1600/thumbnail-c.jpg)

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

**thumbnail type "zoomer"**

![thumbnail a](http://3.bp.blogspot.com/-a4GZ_30ncl0/VS_qEVI5ZJI/AAAAAAAAAOQ/3GtgIdliCe0/s1600/thumbnail-a.jpg)

**thumbnail type "kenburn"**

![thumbnail b](http://2.bp.blogspot.com/-qW2MLYj4rY8/VS_qIneADHI/AAAAAAAAAOY/NCbT3pe8Lf4/s1600/thumbnail-b.jpg)

**thumbnail type "full-width"**

![thumb c](http://2.bp.blogspot.com/-cWdLJki04Ik/VS_qKXTIakI/AAAAAAAAAOg/MhArQX37ZNQ/s1600/thumbnail-c.jpg)




# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.co.uk/2015/04/func-thumbnail.html)

