The Coronavirus Utilities plugin provides built-in compatibility for the plugins listed below.  The extensions or overrides provided by this plugin are also noted:

## Advanced Custom Fields PRO
- Adds two custom WYSIWYG field toolbars: "Inline Text" (allows bold, italic styles), and "Email Content" (bold, italic, links, lists).  "Inline Text" is intended for use in the email editor's article deck fields; "Email Content" is intended for email paragraph rows.

## WordPress SEO (Yoast)
- The utility function `Coronavirus\Utils\Includes\Post\get_thumbnail_id()` for posts will return a post's thumbnail ID, falling back to a social banner image (Twitter, then Facebook), if defined.
