# santaintern-support

Support page for the Santa's Intern iOS game (`com.hongyu.santaintern`): quick answers and a
feedback form. Hosted at https://zhwk022.github.io/santaintern-support/ — in eleven languages:
English at the root, the others under their code (`zh-Hans/`, `zh-Hant/`, `ja/`, `ko/`, `de/`,
`fr/`, `es/`, `it/`, `pt-BR/`, `ru/`). Every storefront of the game links to its own
language's page.

Feedback arrives two ways: the form opens the player's Mail app addressed to zhwk022@126.com
(the last line of the mail names the page's language), or as a GitHub issue via the template
in `.github/ISSUE_TEMPLATE`.

Every `index.html` here is generated; do not edit it by hand. The template and the message
lists are `AppStore/Sites/support/` in the game's repository; `scripts/build_sites.py` renders
them (and checks every language against the English), `scripts/publish_sites.py` sends them
here.

Keep the answers in step with the game and with the store listing: nothing here may promise a
feature the app does not have (Apple checks), and the usual silence is the ring/silent switch,
not a setting.
