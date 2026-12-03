# How to create a Seasonal Experience

A Seasonal Experience (or Seasonal Experience Product) refers to content published under a custom post type to which access is sold via WooCommerce Memberships. Each membership is available for purchase beginning and ending on given dates known as the Enrollment Period.

Child posts which are restricted under this Membership are published weekly for a duration known as the Membership Period. Membership expires two weeks after the Membership Period concludes.

Post type = seasonal_experience
Taxonomies = seasonal_experience_category, seasonal_experience_tag

The default Categories are Winter, Spring, Summer, and Autumn. There are no default Tags. Check the current taxonomy terms for the most up to date list.

## Confirm Variables
Here are the variables which must be declared before making a new Seasonal Experience Product.
1. Title
2. Category
3. 

1. Create a new Seasonal Experience post (parent post) with the appropriate title, category, and featured image, published in Private status.

2. Create a number of child posts with the same category as the parent post, scheduled to be published at incremental dates specified in this run's context.

3. Create a new WooCommerce Membership Plan with the same title as the Seasonal Experience parent post, plus the word Experience prepended (eg "Holding Winter" -> "Experience Holding Winter").

4. 
