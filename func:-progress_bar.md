
-

# Purpose

to make progress bar

# Use

`HtmlHelpers::progress_bar( $options )`

# Option

    $option = array(
      'type' => 'a' ,         //             [optional] value : "a", "b"
      'title' => '' ,         //             [optional]
      'progress' => '' ,      //             [required] value : 0 - 100
      'size' => 'nr' ,        //             [optional] value : 
      'attr' => '' ,          // css class   [optional]
      'color' => 'default' ,  // css color   [optional]
      'rounded' => '1' ,      // round type  [optional] value : 0, 1 , 2 
      'striped' => '' ,       //             [optional - boolean]
      'content' => '' ,       //             [optional]
    );


# Example

    HtmlHelpers::progress_bar( array(
      'progress' => 80,
    ))

# Image

-

# Link

-

