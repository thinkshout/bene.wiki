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


4. Below this text add a web form that includes 
* Name
* Email
* What the problem is

