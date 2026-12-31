# PRC Related Posts (`@prc/related-posts`)

This plugin picks up to five related posts for a post. Editors choose them by hand in an editor panel, the plugin fills the open places from the primary category, and theme templates show the result with a block.

## Code map

- Bootstrap: `prc-related-posts.php`, then `includes/class-plugin.php`.
- PHP: `includes/class-api.php` (selection and cache) and `includes/utils.php`.
- Block: `src/related-posts-query/` (`prc-block/related-posts-query`). Editor panel: `includes/inspector-sidebar-panel/src/`. The panel has its own build script.
- Abilities: `includes/ai-experiment/` (`prc-related-posts/suggest`). It loads only when the WordPress AI plugin is active.
- Depends on: `prc-shared`, `prc-schema-seo` (`Primary_Term`), and `client-mu-plugins/prc-ai/` for the ability.
- Used by: `prc-post-like-types` (the `prc-related-posts` support flag), `prc-wp-admin-dataview` (the `relatedPosts` meta key), and theme files such as `themes/prc-design-system/templates/single.html`.

## Rules: do not break

- `relatedPosts` post meta is saved data. `Plugin::$schema_properties` in `includes/class-plugin.php` defines each item. If you rename the key or a property, the plugin can no longer read the saved choices.
- `includes/class-plugin.php` always loads the block class from the `build` folder, also on a local site. Build after you edit the PHP file in `src/related-posts-query/`. A missing build is a fatal error.
- The candidate pool in `includes/class-api.php` is shared by all visitors. Keep `post_status` set to `publish` in `get_candidate_pool()`. Without it, a logged-in editor can put private posts into the shared cache.
- The pool has its own `last_changed` value in the `relatedPostsPool` cache group. Core bumps the `posts` value on each post meta write, so do not use it here. Code that changes which posts belong in a pool must call `API::flush_candidate_pools()`.
- `_prc_seo_data` holds the primary term of `prc-schema-seo`. `flush_pools_on_primary_term_meta()` in `includes/class-plugin.php` watches that meta key by name.
- `get_related_posts()` in `includes/class-api.php` ignores manual choices on posts dated before 2024-04-18, unless the `_legacy_related_posts_fixed` meta is set. This is on purpose.
- Register the AI feature at `plugins_loaded` priority 11, as `includes/class-plugin.php` does. The base class of the AI plugin does not exist before that.

## Test

- PHP: `npm run test:php -- prc-related-posts` (needs a WordPress test install and database)
- Other PHP tests are standalone scripts. Run one at a time: `php tests/prc-related-posts/phpunit/test-resolve-primary-term.php`
- E2E (dev-env must run): `npx playwright test tests/prc-related-posts/e2e`
- Build: `npx turbo build --filter=@prc/related-posts`
- Add a changeset (`npx changeset`) when you change source files.

## Docs

- Developer docs: `docs/plugins/prc-related-posts/`
- User guide: https://docs.pewresearch.org/plugins/prc-related-posts/user-guide/ (`docs/plugins/prc-related-posts/user-guide.md`)
