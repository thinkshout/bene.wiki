# Accessibility page

1. Create a basic page (here /node/add/page) for Accessibility, I named mine /accessibility
2. Modify the file web/profiles/contrib/bene/themes/bene_parent/templates/html.html.twig to include 
    `<a href="/accessibility" class="visually-hidden focusable skip-link">`
      `{{ 'Accessibility'|t }}`
    `</a>`
3. Include the following text on the page. This text is based on templates found on the W3 page: https://www.w3.org/WAI/planning/org-policies/ Be sure to replace [Org] with the name of the organization for whom we are making this Bene site.


[Org] is committed to ensuring the accessibility of [org site] to persons with disabilities. We are working toward meeting Web Content Accessibility Guidelines (WCAG) 2.0, Level A conformance. This does not include user-generated content. We welcome user input through this process. Each page of the website includes a link to a form inviting users to submit feedback. 
All feedback will be compiled and considered during our review process. We use the process described at Website Accessibility Conformance Evaluation Methodology. Accessibility testing is also part of our publishing workflow for all new content.
Third-party content providers are aware of our web accessibility policy, and we will give priority to vendors who are actively working to meet WCAG 2.0 guidelines.

4. We are using https://www.drupal.org/project/contact_block to place the contact form in a block. So install it using > composer require drupal/contact_block > drush en contact_block.

5. Create a new contact form here /admin/structure/contact. 
Label: Accessibility Feedback
Recipients: choose an email address of someone at the organization who will handle the feedback.
Message: Thank you for your feedback.
Redirect path: <leave this empty>
Auto-reply: <leave this empty>

Manage Fields:
* Description of problem, request, or question: Text(plain, long), required, field_comments_or_questions
* Email Address: Email field_email_address
* Name: Text (plain) field_full_name
* Page where you encountered this problem: Text (plain) field_page_exhibiting_problem

Manage form display:
* disable all fields except
* Name
* Email Address
* Page where you encountered this problem
* Description of problem, request, or question

6. Go to the /admin/structure/block layout page and place a Contact block where you want it with the contact form you just created.

7. Theme the form.


