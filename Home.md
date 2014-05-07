## How to questions.

1. [Activate and scroll to tab on external link click](#activate-and-scroll-to-tab-on-external-link-click)
 * [Edit the link `href` and `class` attributes in template source](#edit-the-link-href-and-class-attributes-in-template-source)
 * [Use the external javascript to add the onclick observers](#use-the-external-javascript-to-add-the-onclick-observers)
2. [Using public events to call javascript on tab activate or deativate](#using-public-events-to-call-javascript-on-tab-activate-or-deativate)

### Activate and scroll to tab on external link click
 There are two possible ways to implement this feature:
 1. ##### Edit the link `href` and `class` attributes in template source:
 ```
<a href="#TAB_ALIAS_FROM_BACKEND" class="easytabs-anchor">Description</a>
 ```
 For Example, the link below will activate the description tab:
 ```
<a href="#product_tabs_description_tabbed" class="easytabs-anchor">Descirption</a>
 ```

 2. ##### Use the external javascript to add the onclick observers.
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

### Using public events to call javascript on tab activate or deativate
There are four public events are available to listen:
  * easytabs:beforeActivate
  * easytabs:afterActivate
  * easytabs:beforeDeactivate
  * easytabs:afterDeactivate

Example:
 ```js
document.observe('easytabs:afterActivate', function(e) {
    var tab      = e.memo.tab,        // string
        content  = e.memo.content,    // dom element
        easytabs = e.memo.easytabs;   // easytabs instance

    console.log(tab + ':' + easytabs.getActivationCount(tab));
});
 ```