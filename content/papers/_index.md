---
title: "Research"
description: "Research papers by Gabriel Rodríguez-Puello."
# The cascade below reaches this page too, so the research page states its own
# build options to stay rendered.
build:
  render: always
  list: always
cascade:
  # Paper dates are circulation/publication years. Showing a month reads as a
  # precise release date the papers do not have, and dated the JMP in the future.
  DateFormat: "2006"
  # Papers are listed in full on this page and have no page of their own.
  # "link" keeps them in the section's page collection (so the list can read
  # their front matter) and keeps their bundled PDFs published, while writing
  # no HTML file for them. Pre-PhD publications override this back to "always",
  # since that list does get its own page.
  build:
    render: link
    list: local
workInProgress:
  - title: "The Impact of Economic Opportunity on Fertility and Family Formation"
  - title: "Perception Over Incidence? Crime, Fear, and Self-Assessed Health in Urban Chile"
    coauthors: "Carlo Caporali, Benjamin Jara, and Ariel Arcos"
  - title: "Class Background Gap and Career Progression Among University Graduates"
    coauthors: "Paul Nystedt"
  - title: "(Mis)Perceived Social Norms: Masculinity and Pro-Environmental Behavior"
    coauthors: "Anna Nordén, Jana Schuetz, Ana Vignolo, and Mimmi Gustafsson"
---
