
![progress home](http://2.bp.blogspot.com/-OVUtLSlEwZY/VS37H5ZK_RI/AAAAAAAAALU/RVACYjCM1o0/s1600/progress_bar-1.jpg)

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

**progress_bar type "a"**

![progress a](http://1.bp.blogspot.com/-_xc6HTTtlJ8/VS37IyD6gLI/AAAAAAAAALc/nXyydoiRXCY/s1600/progress_bar-a.jpg)

**progress_bar type "b"**

![progress b](http://3.bp.blogspot.com/-3ltUAJy9Yno/VS37JtC3jyI/AAAAAAAAALk/NvacyhiMrpk/s1600/progress_bar-b.jpg)

# Link

[Mirror Docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-progressbar.html)

