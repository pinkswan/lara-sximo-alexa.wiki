
![content single a](http://3.bp.blogspot.com/--2crgGQ2PzY/VSxRtIHA6SI/AAAAAAAAAGw/MmzIpFv0de4/s1600/content_single-a.jpg)

# Purpose

to make single content block

# Use

`HtmlHelpers::content_block( $option )`

# Option

    $option = array(
      'type' => 'a' ,       // layout type   [optional] value : "a", "b", "c"
      'title' => '' ,       // title         [required]
      'image' => '' ,       // image         [required]
      'content' => '' ,     //               [required]
      'title_css' => '' ,   //               [optional]
    );


# Example

    HtmlHelpers::content_single( array(
      'type' => 'a' ,
      'title' => 'Home Sample' ,
      'image' => asset('sximo/pages/images/mainb1.png') ,
      'content'=>'Quisque mollis lacus ante, vitae egestas velit. 
                  Fusce sodales, dui eget tristique aliquet, ligula 
                  magna dapibus augue, in ultricies quam tortor ac 
                  lectus. Mauris dui tellus, rhoncus id venenatis 
                  id, porta eu metus. Phasellus venenatis pellentesque l
                  eo eu commodo. ' ,
    ))

# Image

**content_single type "a"**

![content single a](http://3.bp.blogspot.com/--2crgGQ2PzY/VSxRtIHA6SI/AAAAAAAAAGw/MmzIpFv0de4/s1600/content_single-a.jpg)

**content_single type "b"**

![content single b](http://2.bp.blogspot.com/-d8cbSP_XS1U/VSxRxWJuoTI/AAAAAAAAAG8/PnqlusFzU8c/s1600/content_single-b.jpg)

**content_single type "c"**

![content single c](http://1.bp.blogspot.com/-iw4dZ5miiYA/VSxRxL3IZzI/AAAAAAAAAG4/-fqOTehXGXI/s1600/content_single-c.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-contentsingle.html)

