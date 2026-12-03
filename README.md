# Pasteit / JustFan download pages

This is a static single-page Pasteit app. It preserves the original paste editor and hash-based paste viewer while adding direct JustFan post pages at:

```text
https://lustyfan.online/<postid>
```

## JustFan post page

A direct post route reads one row from the public `posts` table in the JustFan Supabase project and maps:

- `link_url` → Free Download
- `premium_link_url` → Premium Download
- `direct_link_url` → Direct Download

Empty or invalid URLs are not rendered. The Free button starts a 15-second countdown, shows `Reward Granted X`, and only then opens the free URL. Premium and Direct open their own URLs immediately. A-ADS unit `2464045` is embedded on the post page and existing Pasteit pages.

## Hostinger deployment

The live domain currently returns a taken-down page, so the repository has not been claimed as deployed yet. In Hostinger:

1. Add `lustyfan.online` to the hosting plan and open its `public_html` directory.
2. Upload `index.html` and `.htaccess` from this repository, replacing only the existing site files after confirming they are not needed.
3. Ensure the domain is connected to the hosting plan. Hostinger provides the exact nameservers or A-record IPs in its dashboard; do not guess them.
4. Enable SSL and verify `https://lustyfan.online/<a-real-post-id>` after DNS propagation.
5. In A-ADS, set the ad unit's checked page/domain to the live domain and run its embedded-code check.

No Hostinger credentials or DNS changes are stored in this repository.
