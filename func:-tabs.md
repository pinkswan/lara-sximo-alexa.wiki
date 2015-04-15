
![tabs a](http://2.bp.blogspot.com/-cSnZj5-jYLQ/VS5wnBOuw0I/AAAAAAAAANA/jI3xTRsih24/s1600/tabs-a.jpg)

# Purpose

create bootstrap tabs

# Use

`HtmlHelpers::tabs( $options )`

# Option

    $option = array(
      'type' => 'a' ,
      'lists' => array(
        array(
          'id' => '' ,
          'title' => '' ,
          'content' => '' ,
        ),
      ) ,
    );


# Example

    HtmlHelpers::tabs( array(
      'type' => 'a' ,
      'lists' => array(
        array(
          'id' => 'faq-1' ,
          'title' => 'Most Question' ,
          'content' => HtmlHelpers::accordion( array(
            'type' => 'a' ,
            'id' => 'acc-1' ,
            'lists' => array(
              array(
                'id' => 'faq-1' ,
                'title' => 'Consectetur adipiscing elit',
                'content' => 'Vestibulum porta felis ut dui commodo
                              imperdiet. Morbi volutpat nisl id metus 
                              scelerisque rhoncus. Fusce nibh diam, 
                              ullamcorper et auctor sit amet, 
                              ullamcorper nec nunc. ' ,
              ),
              array(
                'id' => 'faq-2' ,
                'title' => 'Donec a lacus ac massa.',
                'content' => 'Vestibulum porta felis ut dui commodo 
                              imperdiet. Morbi volutpat nisl id metus 
                              scelerisque rhoncus. Fusce nibh diam, 
                              ullamcorper et auctor sit amet, 
                              ullamcorper nec nunc. ' ,
              ),
              array(
                'id' => 'faq-3' ,
                'title' => 'Sollicitudin eu at libero.',
                'content' => 'Vestibulum porta felis ut dui commodo 
                              imperdiet. Morbi volutpat nisl id metus 
                              scelerisque rhoncus. Fusce nibh diam, 
                              ullamcorper et auctor sit amet, 
                              ullamcorper nec nunc. ' ,
              ),
              array(
                'id' => 'faq-4' ,
                'title' => 'Nulla rhoncus placerat luctus. ',
                'content' => 'Vestibulum porta felis ut dui commodo 
                              imperdiet. Morbi volutpat nisl id metus 
                              scelerisque rhoncus. Fusce nibh diam, 
                              ullamcorper et auctor sit amet, 
                              ullamcorper nec nunc. ' ,
              ),
            ),
          ) ) ,
        ),
        array(
          'id' => 'faq-2' ,
          'title' => 'Work with Alexa' ,
          'content' => '<p>Vestibulum porta felis ut dui commodo 
                        imperdiet. Morbi volutpat nisl id metus 
                        scelerisque rhoncus. Fusce nibh diam, 
                        ullamcorper et auctor sit amet, ullamcorper 
                        nec nunc. </p>
                        <p>Nam id massa ornare nulla vulputate 
                        interdum vel a tellus. Mauris sed porttitor 
                        lorem. Ut sodales dolor et mauris dignissim 
                        euismod. Aenean nibh sapien. </p>
                        <p>sodales vel ullamcorper sit amet, 
                        volutpat in orci. Nulla at adipiscing dui. 
                        Cum sociis natoque penatibus et magnis dis 
                        parturient montes, nascetur ridiculus mus. 
                        Proin aliquet, orci non. </p>' ,
        ),
      ),
    )) 


# Image

**tabs type "a"**

![tabs a](http://2.bp.blogspot.com/-cSnZj5-jYLQ/VS5wnBOuw0I/AAAAAAAAANA/jI3xTRsih24/s1600/tabs-a.jpg)

**tabs type "b"**

![tabs b](http://2.bp.blogspot.com/-iIvSbHqxah0/VS5wp7KgLXI/AAAAAAAAANI/8rr8X1p_sXg/s1600/tabs-b.jpg)

**tabs type "c"**

![tabs c](http://4.bp.blogspot.com/-GCRgtOwIl5w/VS5wsGBrnZI/AAAAAAAAANQ/xF4wi4KRM6U/s1600/tabs-c.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.co.uk/2015/04/func-tabs.html)
