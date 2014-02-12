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

 For example, the code below shows how to add onclick event to the Write Review link:
 ```js
    $$('WRITE_SELECTOR_HERE').first()
        .observe('click', function(e) {
            e.stop();

            var element = e.element(),
                tab     = 'review',
                scroll  = true;
            easytabs.onclick(element , e, tab, scroll);
            $('review-form') && $('review-form').scrollTo(); // scroll to review form
        });
 ```