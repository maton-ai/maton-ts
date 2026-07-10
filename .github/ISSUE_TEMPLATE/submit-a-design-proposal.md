---
name: "🎨 Submit a design proposal"
about: Submit a design to resolve an open issue that has both `needs-design` and `help-wanted` labels
title: ''
labels: ''
assignees: ''

---

<!-- See [CONTRIBUTING.md](../CONTRIBUTING.md#proposing-a-design) for more information.-->

### Link to issue for design submission

<!--
Provide a link to the issue this design is for.

All design submissions must be linked to an open issue that
has both the `needs-design` and `help-wanted` labels.
-->

### Proposed Design

<!--
Describe the design you are proposing to resolve the issue.
-->

### Mockup

<!--
Provide a mockup of the design you are proposing. All mockups should clearly illustrate the API being called and the expected result.

Code blocks can be used to submit a design mockup. Example:

```ts
const maton = new Maton({ apiKey: process.env.MATON_API_KEY });

// proposed: a typed helper for paginating list endpoints
for await (const contact of maton.hubspot.contact.listAll({ limit: 25 })) {
  console.log(contact.id);
}
```
-->
