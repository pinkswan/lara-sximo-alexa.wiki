
![headline center b](http://2.bp.blogspot.com/-uDBwQiYBQVs/VSyaGT9Zt9I/AAAAAAAAAIs/SMWVVJWjx1E/s1600/headline_center-b1.jpg)

# Purpose

create content headline in center position

# Use

`HtmlHelpers::headline_center( $option )`

# Option

    $option = array(
      'type' => 'a' ,          // type       [optional] value : "a", "b"
      'title' => '' ,          //            [required]
      'content' => '' ,        //            [optional]
      'wide_content' => '' ,   //            [optional - boolean]
      'content_css' => '' ,    //            [optional]
    );

# Example

    HtmlHelpers::headline_center( array(
      'title' => 'About <span>Alexa</span>' ,
      'type' => 'a' ,
      'content' => 'Vestibulum porta felis ut dui commodo imperdiet. Morbi 
                    volutpat nisl id metus scelerisque rhoncus. Fusce nibh 
                    diam, ullamcorper et auctor sit amet, ullamcorper nec nunc.' ,
      'wide_content' => 1 ,
    ) ) 


# Image

**headline_center type "a"**

![headline center a](http://4.bp.blogspot.com/-n8cQrbDxTh4/VSyaF23Gj_I/AAAAAAAAAIk/R7WvEGe2tRc/s1600/headline_center-a1.jpg)

**headline_center type "b"**

![headline center b](http://2.bp.blogspot.com/-uDBwQiYBQVs/VSyaGT9Zt9I/AAAAAAAAAIs/SMWVVJWjx1E/s1600/headline_center-b1.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-headlinecenter.html)

