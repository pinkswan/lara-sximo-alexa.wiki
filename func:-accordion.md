![accordidon](http://4.bp.blogspot.com/-bIYOydIQIL0/VSxXiufzJmI/AAAAAAAAAHQ/1Wg61l4DkYM/s1600/accordion-home.jpg)

## Purpose

to make bootstrap accordion

## Use

`HtmlHelpers::accordion( $option )`

## Option

    $option = array(
      'id' => '' ,           // accordion id            [required]
      'type' => 'a' ,        // accordion color style   [optional]  value: a , b 
      'list' => array(
        array(
          'id' => '' ,       // accordion item id       [required]
          'title' => '' ,    // the title               [required]
          'content' => '' ,  // the content             [required]
        ),
      ),
    );

## Example

    HtmlHelpers::accordion( array(
      'id' => 'faq-a' ,
      'lists' => array(
        array(
          'id' => 'faq-a-1' ,
          'title' => 'System Requirement' ,
          'content' => 'Quisque mollis lacus ante, vitae egestas velit. 
                        Fusce sodales, dui eget tristique aliquet, ligula 
                        magna dapibus augue'.
              HtmlHelpers::check_list( array(
                'lists' => array(
                              'Mauris dui tellus', 
                              'Rhoncus id venenatis id', 
                              'porta eu metus.'
                           ) ,
              )) 
              ,
        ),
        array(
          'id' => 'faq-a-2' ,
          'title' => 'Installation' ,
          'content' => 'Quisque mollis lacus ante, vitae egestas velit. 
                        Fusce sodales, dui eget tristique aliquet, ligula 
                        magna dapibus augue, in ultricies quam tortor ac lectus.  
                        Mauris dui tellus, rhoncus id venenatis id, porta eu metus. 
                        Phasellus venenatis pellentesque leo eu commodo.' ,
        ),
        array(
          'id' => 'faq-a-3' ,
          'title' => 'Basic Knowledge' ,
          'content' => 'Quisque mollis lacus ante, vitae egestas velit. 
                        Fusce sodales, dui eget tristique aliquet, ligula 
                        magna dapibus augue, in ultricies quam tortor ac lectus. 
                        Mauris dui tellus, rhoncus id venenatis id, porta eu metus. 
                        Phasellus venenatis pellentesque leo eu commodo.' ,
        ),
        array(
          'id' => 'faq-a-4' ,
          'title' => 'Getting Started' ,
          'content' => 'Quisque mollis lacus ante, vitae egestas velit. 
                        Fusce sodales, dui eget tristique aliquet, ligula 
                        magna dapibus augue, in ultricies quam tortor ac lectus.
                        Mauris dui tellus, rhoncus id venenatis id, porta eu metus.
                        Phasellus venenatis pellentesque leo eu commodo.' ,
        ),
        array(
          'id' => 'faq-a-5' ,
          'title' => 'Create Module' ,
          'content' => 'Quisque mollis lacus ante, vitae egestas velit. 
                        Fusce sodales, dui eget tristique aliquet, ligula 
                        magna dapibus augue, in ultricies quam tortor ac lectus. 
                        Mauris dui tellus, rhoncus id venenatis id, porta eu metus.
                        Phasellus venenatis pellentesque leo eu commodo.' ,
        ),
      ) ,
    ))

## Image

**Accordion type = "a"**
- rounded border
- underline on mouseover

![Accordion type a](http://1.bp.blogspot.com/-VsuiyD4NKRQ/VSxbgp1ef2I/AAAAAAAAAHg/kEHD8ARHUXs/s1600/accordion-a2.jpg)

**Accordion type = "b"**
- boxed border
- hightlighted on mouseover

![Accordion type b](http://4.bp.blogspot.com/-bIYOydIQIL0/VSxXiufzJmI/AAAAAAAAAHQ/1Wg61l4DkYM/s1600/accordion-home.jpg)

## Link

[Mirror docs](http://larasximothemealexadoc.blogspot.com/2015/04/func-accordion.html)