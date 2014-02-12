### How to questions.
1. ####Activate and scroll to tab on external link click
 ```js
    $$('WRITE_SELECTOR_HERE').first()
        .observe('click', function(e) {
            e.stop();

            var element = e.element(),
                tab     = 'review',
                scroll  = true;
            easytabs.onclick(element , e, tab, scroll);
        });
 ```

 For example, the code below shows how to add onclick event to the ```Write Review``` and ```Read Reviews``` links:
 ```js
    $$('.rating-links a, .no-rating a').each(function(el) {
        el.observe('click', function(e) {
            e.stop();

            easytabs.onclick(el, e, 'review', true);
            if (el.href.indexOf('#review-form') > -1) {
                $('review-form') && $('review-form').scrollTo();
            }
        });
    });
 ```