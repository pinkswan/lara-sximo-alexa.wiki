![breadcrumb type b](http://2.bp.blogspot.com/-jayFRBCRvKQ/VSonOPWl16I/AAAAAAAAAC4/zbx47d-FPCE/s1600/breadcrumb-b.jpg)


## Purpose
to make simple breadcrumb with title and sub title

## Use
`HtmlHelpers::breadcrumb( $option )`


## Option

    $option = array(
      'type' => 'a' ,      // breadcrumb type       [optional]   value : "a" , "b"
      'title' => '' ,      // title                 [required]
      'subtitle' => '' ,   // sub title             [optional]
      'bgclass' => '' ,    // css background        [optional]
      'bgimage' => '' ,    // url image             [optional]
      'lists' => array(
        array(
          'title' => '' ,  // link title            [required]
          'link' => '' ,   // link url              [required]
        ),
      ),
    );

## Example

    HtmlHelpers::breadcrumb( array(
      'title' => 'FAQ' ,
      'subtitle' => 'Frequent Asked Question' ,
      'type' => 'a' ,
      'bgimage' => asset('sximo/pages/images/maina14.jpg') ,
      'lists' => array(
        array(
          'title' => 'Home' ,
          'link' => url(''),
        ),
        array(
          'title' => 'Pages' ,
          'link' => url(''),
        ),
        array(
          'title' => 'FAQ' ,
        ),
      ) ,
    ) ) 


## Image

**Breadcrumb type = "a"**

![breadcrumb type a](http://4.bp.blogspot.com/-Qv0DT6YAnVI/VSonMiH6WzI/AAAAAAAAACw/MT-T6cLSgyk/s1600/breadcrumb-a.jpg)

**Breadcrumb type = "b"**

![breadcrumb type b](http://2.bp.blogspot.com/-jayFRBCRvKQ/VSonOPWl16I/AAAAAAAAAC4/zbx47d-FPCE/s1600/breadcrumb-b.jpg)


## Link

[Mirror docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-breadcrumb.html)
