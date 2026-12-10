# How to create a Seasonal Experience

A Seasonal Experience (or Seasonal Experience Product) refers to content published under a custom post type to which access is sold via WooCommerce Memberships. Each membership is available for purchase beginning and ending on given dates known as the Enrollment Period.

Child posts which are restricted under this Membership are published weekly for a duration known as the Experience Period. The Experience Period ends one week after the final child post is published. Membership expires one week after the Experience Period ends.

Post type = seasonal_experience
Taxonomies = seasonal_experience_category, seasonal_experience_tag

The default Categories are Winter, Spring, Summer, and Autumn. There are no default Tags. Check the current taxonomy terms for the most up to date list.

## Confirm Variables
Here are the variables which must be declared before making a new Seasonal Experience Product:
1. Post Title
2. Post Category
3. Product Price
4. Product Description (ideally rich text with H3s)
5. Enrollment Period Start (product is available for purchase) and End (product cannot be purchased) dates
6. Experience Period Start (the first child post is published) and End (one week after the final child post is published) dates. Membership expires one week after the Experience Period ends, which is two weeks after the final child post is published.
7. Number of child posts
8. Titles for child posts
9. Purchasing Discount granted to members (product category, discount type, and amount)

For each run, the user should provide these details. If any details are unclear, get clarification before executing the run.

## Build the Backend
1. Create a new Seasonal Experience post (parent post) with the appropriate title, category, and featured image, published in Published status.

2. Create a number of child posts with the same category as the parent post, scheduled to be published weekly through to the Experience Period.

3. Create a new WooCommerce Membership Plan with the same title as the Seasonal Experience parent post, plus the word Experience prepend (eg "Holding Winter" -> "Experience Holding Winter"). Leave access as manual (it will update when the Product is made in a later step) and length as fixed dates from the start of the Enrollment Period to one week after the Experience Period ends. Under the Membership Plan's Restrict Content create a rule to restrict the parent and child posts associated with this Experience (accessible immediately). When adding the plan rules by script, pass each rule as a plain data array, and include the plan ID in each array, for example 'membership_plan_id' => 1471. Without it the rules save silently against no plan and do not appear. Set the Purchasing Discounts granted as defined in the variables declared in this run's context. Set the Members Area to include only Content and Discounts.

4. Create a FluentCRM Tag named with the Seasonal Experience parent post title followed by the current year.

5. Create a WooCommerce Product (simple, virtual, title = Seasonal Experience parent post title) with the price declared in this run's context, and the product categories wisdom-practice and seasonal-experience. Purchase grants access to the Membership Plan created for this run. Purchase of the product force-subscribes the customer as an active contact in the relevant FluentCRM Tag (which is a setting on the WooCommerce product). The catalog visibility should be Hidden by default.

6. For the Product, Parent and Child Posts created in this run, assign each a unique horizontal-orientation Featured Image from a CC0 or royalty-free source such as https://pexels.com

## Update the Frontend
The perennial sales page for the seasonal experiences is /seasonal-experiences. On that page is embedded [elementor-template id="1450"]

Inside that template there are shortcodes that reference the existing expereince's WC Product ID:
[magic_meta id="1234" key="post_title" ]
[magic_meta id="1234" key="featured_image" size="large"]
[magic_meta id="1234" key="description"]
[add_to_cart id="1234" show_price="true"]

## Disabling Purchases and Closing Enrollment
After the enrollment period closes, the user will manually update the product status as Draft. They will then set the template in the sales page to hidden, and they will reveal or create the "sorry, enrollment closed" message.

Replace the existing id with the id for the current experience. The admin may have the Elementor Template in a hidden condition on the live page, which is fine and you should leave it as-is, just update the id number in the template itself and inform the user that they need to "unhide" the template.
