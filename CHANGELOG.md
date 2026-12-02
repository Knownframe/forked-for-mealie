# Forked Changelog

Released versions of Forked on the App Store, newest first. Each entry is the
version's App Store "What's New" text. Planned work is in the
[roadmap](ROADMAP.md).

## 2026.12.1

Big libraries load fast, and a tap on a step's time starts its timer.

- Large Mealie libraries download recipe details in minutes, not hours, and
  pick up where they stopped when you come back to the app
- Force Full Sync downloads again only the recipes that changed
- Tap a time in a recipe's steps, like "5 minutes", to start a timer
- Edit a recipe's tools in the editor
- New recipes start with your household's recipe settings
- A recipe deleted in Mealie no longer holds back cooked marks or recipe pages
- Undo Reroll keeps a cooked meal cooked, and Hosting stays smooth during a
  sync

## 2026.12.0

Shopping stays in step with Mealie, and Forked comes to iPad.

- Shopping syncs with one of your Mealie shopping lists, both ways, free. Link
  it once and changes go both ways, offline too. If an item changed in both
  places, Mealie's version wins and yours is kept in Sync Conflicts
- Cookbooks: make folders, or smart cookbooks from tags, categories,
  ingredients, cook time, or title words, in Library › Cookbooks. A Holidays
  cookbook is offered through December
- Save a recipe from Safari: share the page to Forked, check it, and save.
  Library's + also has Bulk Import for many links at once
- Made for iPad, with two-column recipes, a Plan sidebar, keyboard shortcuts,
  and drag and drop
- Read and write recipe comments. Marking a meal cooked adds it to the
  recipe's timeline, with an optional note or photo
- Filters take several tags, categories, and ingredients at once, plus
  exclusions. Filters and Search are now icons at the top right
- Ingredients you type link to the foods and units already in your Mealie
  library. Check Ingredients offers a close match, and Forked adds a food only
  when you choose to
- Steps, notes, and descriptions show Markdown, and photos from your Mealie
  server
- Add a second server address for when your home one doesn't answer
- On iOS 26, step timers can ring as alarms until you stop them
- Duplicate and print recipes, open attached files, and change a recipe's
  settings
- Christmas in Quick Picks: your Christmas dishes, drinks, and bakes, from
  stollen to tourtière, through Christmas Day
- Pick an app icon, Standard, Autumn, or Winter, in Settings › Appearance ›
  App Icon
- Forked Pro: mark a hosted meal's dishes cooked, and find hosted meals in
  Plan History
- Big libraries sync several times faster, and Quick Picks and new plans no
  longer stall
- Recipes you delete or edit no longer linger out of date in My Picks, Plan,
  Hosting, or Cookbooks

Editing, importing, and Shopping sync need Mealie 3.21 or later. Everything
you use today remains free.

## 2026.11.1

Recipe times are back for Mealie 3.29 and later.

- Mealie 3.29 changed how it stores prep, cook, and total times. Forked now
  reads them, so your recipe pages, Library, Quick Picks and Plan time filters,
  and widgets show times again. Recipes already on your iPhone are updated on
  their own, with nothing to resync.
- Changing a time in Forked saves it the way your Mealie version expects, and
  keeps any note after it, like "plus overnight".
- On a slow server, a recipe you create or import is no longer sent twice,
  which could double its ingredients and steps.

## 2026.11.0

Host a big meal, and cook with your iPhone in reach.

- New in Forked Pro: Host a Meal. Plan a big meal for a date and your guests,
  scale every dish, and follow a timeline that works back from serving. Make-
  ahead dishes get their own section, and appetizers or dessert can come out
  at their own time
- New in Forked Pro: Cook Together. Cook several dishes at once, one step at a
  time, with each dish's timer on top
- Share meals from your plan as a menu card with photos and a note (free). A
  hosted meal's card can show serving times
- Start Cooking shows the ingredients each step needs
- Step timers run on your Lock Screen and in the Dynamic Island, several at
  once. Stop one right from the Lock Screen, or from the timer pill above the
  tabs
- Widgets for your Home Screen and Lock Screen: what's next to cook, your plan
  with photos, and what's left to buy
- Ask Siri "What's next to cook?" or to add something to Shopping, open a
  favorite recipe by name, and find recipes in Spotlight (iOS 18 and later)
- Import a recipe from almost any cooking website: in Library, tap + and
  choose From a Link, then check it before it's saved
- Recipe pages list the tools you'll need and warn about allergens; tap a
  Quick Picks card to open its recipe
- Shopping shows what you're adding, suggests foods as you type, and lets you
  drag items into your own order
- Pick any recipe for your plan, drinks and desserts included
- Edit nutrition, and create or rename tags and categories
- Changes on your server arrive within minutes, and large libraries download
  faster, with time left shown
- Your plans, Plan History, Household data, and unsent edits are now included
  in iPhone backups
- Households can notify you when someone joins or leaves, or changes the
  shared plan or list. Choose which in Profile › Household
- Search Plan History by recipe, or by "last week" or "last month"
- Allergy and diet matching knows more foods
- Settings › Storage shows what Forked keeps on your iPhone and in iCloud

Importing and editing need Mealie 3.21 or later. Everything you use today
remains free.

## 2026.10.1

Fixes from your launch feedback, thank you.

- Ingredients read as written. Lines that Mealie kept as plain text, like "2
  tablespoons unsalted butter", no longer show just "2 2", and they scale,
  copy, and add to Shopping correctly. Allergy and diet filters now see those
  foods too.
- Behind Cloudflare Access or Pangolin? Add your proxy's request headers under
  Connection Options. They stay in this iPhone's Keychain and go only to your
  server.
- Editing a recipe no longer adds a duplicate tag like "instant-pot" beside
  "Instant Pot".
- The editor's tag and category lists fill in when opened from a recipe.
- Edit Connection checks a plain-HTTP home server without the long wait.

## 2026.10.0

Your whole Mealie library, now native in Forked.

- Library: browse every recipe as photo cards, search ingredients and steps,
  filter by tag, category, favorites, rating, or cook time, and add any recipe
  to your plan or Shopping list
- Recipes are saved for offline reading: big photo, checkable ingredients with
  section headings, numbered steps, and servings that scale the amounts
- Edit recipes, add new ones, and replace photos. Changes save to your server
  and wait safely while you're offline
- Favorite and rate from recipes, Library, and Quick Picks
- If a recipe changed on the server while you were editing, Forked shows both
  versions and lets you choose
- Sign in with your Mealie username and password; Forked never stores the
  password
- Diets like vegan, halal, or dairy free now leave out recipes that don't fit,
  and allergy matching understands more ways of saying things, like "milk" or
  "nut allergy"
- Move Shopping items between sections, and Forked remembers where they go. On
  iPhones with Apple Intelligence, items Forked doesn't recognize are sorted on
  the device
- Reorder plan meals, add My Picks to your plan, and start a step's timer in
  one tap
- Start Cooking keeps the screen on, and Keep Screen On in Settings keeps your
  iPhone awake anywhere in Forked
- Households are more dependable: joining starts as soon as you tap the
  invitation, a sync the organizer turns off stays off, and shared meals fill
  in as soon as their recipe arrives
- Settings now opens from the gear on your Profile tab

Editing, favorites, ratings, and new recipes need Mealie 3.21 or later.
Everything you use today remains free.

## 2026.8.1

Forked Pro is available to buy in the App Store. No other changes from
2026.8.0.

## 2026.8.0

Households: cook from one plan together. A Forked Pro owner can invite up to
four people to share a meal plan and shopping list. Everyone's edits sync
through iCloud, while credentials, dietary preferences, and Plan History stay
private.

Forked Pro, a $9.99 one-time purchase with Family Sharing, also adds:

- Plan History and Use This Plan Again
- Reuse Ingredients, to favor meals that share ingredients
- Avoid Recent Meals

Also new for everyone:

- Nutrition at a glance: calories per serving with a protein, fat, and carb bar
- Quantities read as fractions, like ½ teaspoon, in recipes and Shopping
- Emoji avatars for Chef Profiles, with a picker organized by category
- Swipe between steps while cooking, and step timers start at the time the
  step calls for
- Swipe to remove a cooked meal from your plan
- Undo a Keep in Quick Picks, and saved picks now use a bookmark
- Shopping tells you when an item was merged, and combines duplicates like
  "garlic" and "fresh garlic"
- Setup accepts a pasted server address and shows recipe sync progress
- Review and remove duplicate Chef Profiles
- Tap a tab again to jump back to the top
- Better layouts at the largest text sizes

Everything you use today remains free.

## 2026.7.1

- Improved reliability and safety when reconnecting to or switching recipe
  servers
- Better recovery from slow, interrupted, and malformed server responses while
  keeping saved recipes available
- Improved Shopping edits and cooking-timer restoration
- Accessibility refinements across Quick Picks and app controls

## 2026.7.0

- Your already-synced recipes, Meal Plans, Quick Picks, and Shopping list stay
  ready through slow or temporarily unavailable server connections
- Settings > Sync now shows connection condition and retry timing, with Manual
  Sync always available
- Recipe Detail is easier to read: select and copy text across titles,
  ingredients, and instructions
- Fixed Recipe Detail text overflowing its bounds at larger text sizes
- Original recipe links now open normally in Safari, with Reader available
  when supported

## 2026.5.1

- New global Shopping tab: build one persistent grocery list from meal plans,
  selected My Picks, and manual ingredients
- Smarter shopping merges add compatible quantities together, preserve
  incompatible units, and keep source context
- Sync controls moved into Settings so the main tabs focus on cooking
  workflows
- New Chef Profile controls let you prefer Mealie favorites or ignore
  low-rated recipes without writing changes back to your server
- Meal Plan and Add-a-Meal now use the same profile-aware ranking and
  filtering path
- Shopping polish: search, collapsible sections, bottom-right add panel with
  quantities and units, multi-line paste, swipe to remove, pull to refresh,
  clear checked/all, and share

## 2026.4.35

- More reliable ingredient sync for large Mealie libraries, with live progress
  and automatic retries while Forked is open
- Gentler pacing for slower or proxied Mealie servers, reducing timeout
  pressure during full syncs
- Quick Picks and meal plans prioritize recipes you are viewing, so
  ingredients, allergy checks, and dietary matches catch up sooner
- Mealie favorites and ratings now appear throughout Forked without writing
  changes back to your server
- Faster image loading plus accessibility polish across meal planning,
  profiles, and cooking mode
- Various bug fixes

## 2026.4.3

- Faster, more reliable ingredient sync for large Mealie libraries, with live
  progress while Forked stays open
- Quick Picks and meal plans now prioritize recipes you are viewing, so
  ingredient and dietary checks catch up sooner
- Smoother performance across Quick Picks, meal plans, shopping lists, recipe
  pickers, and settings
- Added Rate Forked / Share Forked actions, improved review prompts, and fixed
  a Step by Step launch crash

## 2026.4

- HTTPS on your LAN: optional support for mkcert and self-signed certs on
  private-network Mealie servers, with clearer onboarding when a private DNS
  name needs a publicly trusted certificate
- Faster, gentler sync that protects weaker Mealie installs from timeout
  pressure, with batched ingredient persistence and live progress while the
  app stays open
- Performance passes across Quick Picks, meal plans, shopping lists, recipe
  pickers, and settings: snappier scrolling, faster reopen, less stutter
- Network reliability behind HTTPS proxies: shared host governor prioritizes
  interactive work and prevents retry amplification
- Full accessibility coverage: all seven applicable App Store accessibility
  labels now supported, plus first-use hints, tap-to-dismiss keyboard, and
  visible selected states
- Various bug fixes and enhancements

## 2026.3

The first release: Quick Picks from your Mealie library, meal plans, Chef
Profiles synced through iCloud, a shopping list that combines ingredients,
step-by-step cooking that keeps the screen on, and optional tips.
