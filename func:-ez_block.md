
![ez block](http://2.bp.blogspot.com/-67aOz93AP4I/VSx2ERlpfZI/AAAAAAAAAIE/yolfeou1AMc/s1600/ez_block-home.jpg)

# Purpose

to make easy block content

# Use

`HtmlHelpers::ez_block( $option )`

# Option

    $option = array(
      'type' => 'c' ,      // type         [optional] value : "a" , "c"
      'title' => '' ,      //              [required]
      'icon' => '' ,       //              [required for type="c"]
      'content' => '' ,    //              [required]
      'attr' => '' ,       //              [optional]
      // option below for type "a" only
      'image' => '' ,      //              [required]
      'category' => '' ,   //              [required]
      'rating' => '' ,     //              [required]
      'link' => '' ,       //              [required]
      'badge_css' => '' ,  //              [optional]
    );


# Example

    HtmlHelpers::ez_block( array(
      'type' => 'a' ,
      'image' => 'sximo/pages/images/maina8.jpg' ,
      'attr' => 'bg-blue' ,
      'category' => 'cloud' ,
      'title' => 'What is Alexa Template' ,
      'icon' => 'fa fa-bell-o' ,
      'link' => '#' ,
      'rating' => '3.5' ,
      'content' => 'Quisque mollis lacus ante, vitae egestas velit. Fusce sodales, dui eget tristique aliquet.' ,
    )) 


# Image

**ez_block type "a"**

![ez block a](http://3.bp.blogspot.com/-5-wrSdET6nA/VSx2DfMRt6I/AAAAAAAAAH0/ufXOCXcG4IY/s1600/ez_block-a.jpg)

**ez_block type "c"**

![ez block c](http://1.bp.blogspot.com/-fi8w7_ge7CE/VSx2DWj7-hI/AAAAAAAAAH4/cKf3AUdR5gs/s1600/ez_block-c.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-ezblock.html)

