
![team b](http://1.bp.blogspot.com/-7fgfwGOgSH8/VS9PHzQxW_I/AAAAAAAAANs/YwwYT6ko_5Q/s1600/team-b.jpg)

# Purpose

create one rows of team block

# Use

`HtmlHelpers::team( $options )`

# Option

    $option = array(
      'type' => 'a' ,        //               [optional] val : "a", "b"
      'lists' => array(
        array(
          'image' => '' ,    // url           [required]
          'name' => '' ,     //               [required]
          'position' => '' , // team position [required]
          'content' => '' ,  // description   [required]
        ),
      ) ,
    );


# Example

    HtmlHelpers::team( array(
      'type' => 'b' ,
      'lists' => array(
        array(
          'image' => asset('sximo/pages/team/team01.jpg') ,
          'name' => 'Mango' ,
          'position' => 'Software Developer' ,
          'content' => 'Proin et augue vel nisi rhoncus 
                        tincidunt. Cras venenatis, magna id sem 
                        ipsum mi interduml' ,
        ),
        array(
          'image' => asset('sximo/pages/team/team02.jpg') ,
          'name' => 'B-Seth' ,
          'position' => 'Software Developer' ,
          'content' => 'Proin et augue vel nisi rhoncus 
                        tincidunt. Cras venenatis, magna id sem 
                        ipsum mi interduml' ,
        ),
        array(
          'image' => asset('sximo/pages/team/team03.jpg') ,
          'name' => 'U Dean' ,
          'position' => 'Software Developer' ,
          'content' => 'Proin et augue vel nisi rhoncus 
                        tincidunt. Cras venenatis, magna id sem 
                        ipsum mi interduml' ,
        ),
      ),
    ) ) 


# Image

**team type "a"**

![team a](http://1.bp.blogspot.com/-tvc3Xn5zTYE/VS9PEnVx2mI/AAAAAAAAANk/oy6fv5l6OZM/s1600/team-a.jpg)

**team type "b"**

![team b](http://1.bp.blogspot.com/-7fgfwGOgSH8/VS9PHzQxW_I/AAAAAAAAANs/YwwYT6ko_5Q/s1600/team-b.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.co.uk/2015/04/func-team.html)

