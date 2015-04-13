
![content block wild](http://3.bp.blogspot.com/-1CAFUjflfig/VSuHOJmCX4I/AAAAAAAAAGc/TQWcoMym9vQ/s1600/content_block-wild.jpg)

# Purpose

to make content block

# Use

`HtmlHelpers::content_block( $option )`

# Option

    $option = array(
      'lists' => array(
        array(
          'icon' => '' ,          // icon css    [required]
          'title' => '' ,         //             [required]
          'content' => '' ,       //             [required]
        ),
      ),
      'title_css' => 
             'text-uppercase ' ,  //             [optional]
    );

## Icon Option

**icon with default color**

- box-b 
- box-o icon-color-default
- rounded-b
- rounded-o icon-color-default
- circle-b
- circle-o icon-color-default

**icon with other color**

- box-b bg-*
- box-o icon-color-*
- rounded-b bg-*
- rounded-o icon-color-*
- circle-b bg-*
- circle-o icon-color-*

**available color**

- aqua
- blue
- brown
- dark-blue
- green
- grey
- light
- light-green
- ligth-grey
- orange
- purple
- red
- sea
- yellow 


# Example

    HtmlHelpers::content_block ( array(
      'lists' => array(
        array(
          'title' => 'Fully responsive' ,
          'icon' => 'circle-b icon-link ' ,
          'content' => 'At vero eos et accusato odio dignissimos ducimus qui blanditiis praesentium voluptatum.' ,
        ),
        array(
          'title' => 'Modern Design' ,
          'icon' => 'circle-b icon-paper-plane' ,
          'content' => 'At vero eos et accusato odio dignissimos ducimus qui blanditiis praesentium voluptatum.' ,
        ),
        array(
          'title' => 'Fowerpul Slides' ,
          'icon' => 'circle-b fa fa-refresh' ,
          'content' => 'At vero eos et accusato odio dignissimos ducimus qui blanditiis praesentium voluptatum.' ,
        ),
        
      ),
    )) 


# Image

![content block rounded](http://1.bp.blogspot.com/-Pi5vhDUPyfU/VSuHLVifaQI/AAAAAAAAAGU/-Em-QYJIuhc/s1600/content_block-rounded.jpg)

![content block box](http://1.bp.blogspot.com/-8zZjgP2D9UU/VSuHH8Q-07I/AAAAAAAAAGE/k-sLPhNRL2c/s1600/content_block-box.jpg)

![content block circle](http://4.bp.blogspot.com/-Qi1aQu-DiU0/VSuHJvfEpLI/AAAAAAAAAGM/D7pPVac6Ovc/s1600/content_block-circle.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.co.uk/2015/04/func-contentblock.html)

