
![single block](http://2.bp.blogspot.com/-MdqclTgKXxI/VS4LupkNHvI/AAAAAAAAAMM/qeqIYf_0Ets/s1600/single_block-1.jpg)

# Purpose

make single line block

# Use

`HtmlHelpers::single_block( $options )`

# Option

    $option = array(
      'columns' => '4' ,     //         [optional]
      'lists' => array(
        array(
          'type' => '' ,     //         [optional] value : "", "image", "youtube", "vimeo"
          'src' => '' ,      //         [required]
          'content' => '' ,  // label   [optional]
        ),
      ),
    );


# Example
 
    HtmlHelpers::single_block( array(
      'columns' => '3' ,
      'lists' => array(
        array(
          'type' => '',
          'src' => HtmlHelpers::carousel( array(
            'type' => 'a' ,
            'id' => 'mini-carousel' ,
            'lists' => array(
              array(
                'image' => asset('sximo/pages/images/main10.jpg') ,
              ),
              array(
                'image' => asset('sximo/pages/images/maina7.jpg') ,
              ),
              array(
                'image' => asset('sximo/pages/images/maina11.jpg') ,
              ),
            ),
          ))  ,
          'content' => 'Vestibulum porta felis ut dui commodo imperdiet. Morbi volutpat nisl id metus scelerisque rhoncus.' ,
        ),
        array(
          'type' => 'image' ,
          'src' => asset('sximo/pages/images/main23.jpg') ,
          'content' => 'Vestibulum porta felis ut dui commodo imperdiet. Morbi volutpat nisl id metus scelerisque rhoncus.' ,
        ),
        array(
          'type' => 'vimeo' ,
          'src' => '47911018' ,
          'content' => 'Vestibulum porta felis ut dui commodo imperdiet. Morbi volutpat nisl id metus scelerisque rhoncus.' ,
        ),

    )))


# Image

![single block](http://1.bp.blogspot.com/-gT7M4CR-Bhg/VS4LrgBx27I/AAAAAAAAAME/ivci0VjFEXw/s1600/single_block.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.co.uk/2015/04/func-singleblock.html)

