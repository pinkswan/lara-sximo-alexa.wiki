
![porto ](http://2.bp.blogspot.com/-xVa45ycmZk8/VS2bdFuhwEI/AAAAAAAAALE/Dd3wZt4S3lo/s1600/portfolio-2.jpg)

# Purpose

create portfolio from list

# Use

`HtmlHelpers::portfolio( $options )`

# Option

    $option = array(
      'columns' => '4' ,      //             [optional]
      'filter' => array(      
        array(
          'title' => '' ,     // caption     [required]
          'category' => '' ,  // match label [required]
        ),
      ) ,
      'lists' => array(
        array(
          'link' => '' ,      // url         [required]
          'title' => '' ,     //             [required]
          'image' => '' ,     // url img     [required]
          'content' => '' ,   //             [optional]
          'category' => '' ,  // match label [required]
        ),
      ),
    );


# Example

    HtmlHelpers::portfolio( array(
      'filter' => array(
        array(
          'title' => 'UI Design' ,
          'category' => 'cat-1' ,
        ),
        array(
          'title' => 'Web Depelovment' ,
          'category' => 'cat-2' ,
        ),
        array(
          'title' => 'Photographi' ,
          'category' => 'cat-3' ,
        ),
        array(
          'title' => 'Application' ,
          'category' => 'cat-4' ,
        ),
        array(
          'title' => 'Logo' ,
          'category' => 'cat-5' ,
        ),
      ),
      'lists' => array(
        array(
          'title' => 'Web 1' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-2' ,
          'image' => asset('sximo/pages/portopolio/web/1.jpg') ,
        ),
        array(
          'title' => 'Web 2' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-2' ,
          'image' => asset('sximo/pages/portopolio/web/2.jpg') ,
        ),
        array(
          'title' => 'Web 3' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-2' ,
          'image' => asset('sximo/pages/portopolio/web/3.jpg') ,
        ),
        array(
          'title' => 'Web 4' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-2' ,
          'image' => asset('sximo/pages/portopolio/web/4.jpg') ,
        ),
        
        
        array(
          'title' => 'UI 1' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-1' ,
          'image' => asset('sximo/pages/portopolio/card/1.jpg') ,
        ),
        array(
          'title' => 'UI 2' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-1' ,
          'image' => asset('sximo/pages/portopolio/card/2.jpg') ,
        ),
        array(
          'title' => 'UI 3' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-1' ,
          'image' => asset('sximo/pages/portopolio/card/3.jpg') ,
        ),
        array(
          'title' => 'UI 4' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-1' ,
          'image' => asset('sximo/pages/portopolio/card/4.jpg') ,
        ),
        array(
          'title' => 'UI 5' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-1' ,
          'image' => asset('sximo/pages/portopolio/card/5.jpg') ,
        ),


        array(
          'title' => 'Photo 1' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-3' ,
          'image' => asset('sximo/pages/portopolio/icon/1.jpg') ,
        ),
        array(
          'title' => 'Photo 2' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-3' ,
          'image' => asset('sximo/pages/portopolio/icon/2.jpg') ,
        ),
        array(
          'title' => 'Photo 3' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-3' ,
          'image' => asset('sximo/pages/portopolio/icon/3.jpg') ,
        ),
        array(
          'title' => 'Photo 4' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-3' ,
          'image' => asset('sximo/pages/portopolio/icon/4.jpg') ,
        ),
        array(
          'title' => 'Photo 5' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-3' ,
          'image' => asset('sximo/pages/portopolio/icon/5.jpg') ,
        ),
        
        
        array(
          'title' => 'Apps 1' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-4' ,
          'image' => asset('sximo/pages/portopolio/app/1.jpg') ,
        ),
        array(
          'title' => 'Apps 2' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-4' ,
          'image' => asset('sximo/pages/portopolio/app/2.jpg') ,
        ),
        array(
          'title' => 'Apps 3' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-4' ,
          'image' => asset('sximo/pages/portopolio/app/3.jpg') ,
        ),
        
        
        array(
          'title' => 'Logo 1' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/1.jpg') ,
        ),
        array(
          'title' => 'Logo 2' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/2.jpg') ,
        ),
        array(
          'title' => 'Logo 3' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/3.jpg') ,
        ),
        array(
          'title' => 'Logo 4' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/4.jpg') ,
        ),
        array(
          'title' => 'Logo 5' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/5.jpg') ,
        ),
        array(
          'title' => 'Logo 6' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/6.jpg') ,
        ),
        array(
          'title' => 'Logo 7' ,
          'content' => 'Lorem ipsum dolor sit amet.' ,
          'link' => '#' ,
          'category' => 'cat-5' ,
          'image' => asset('sximo/pages/portopolio/logo/7.jpg') ,
        ),
        
        
      ),
    )) 


# Image

![porto](http://2.bp.blogspot.com/-rUTSAIaUEEY/VS2bcBXT9_I/AAAAAAAAAK8/wOWPWkRJa34/s1600/portfolio-1.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-portfolio.html)

