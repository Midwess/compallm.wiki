[![Colorful city lights through raindrops](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-city-lights-e54345a5ebc8.jpg)](https://unsplash.com/photos/raindrops-on-window-with-city-lights-64tzklnRPf8)

# Account settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Account settings

Account-management actions remain planned. Personal settings cover preferences, profile information, and account management. Profile edits require an explicit save. Signout follows the implemented session revocation and cookie-clearing behavior in [Login](https://github.com/Midwess/compallm/wiki/Login).

The proposed account-deletion flow requires explicit confirmation identifying the signed-in account. The confirmation phrase is `I want to delete <account email>`; deletion cannot proceed until it matches. Opening or cancelling confirmation does not delete data. Account-deletion APIs are not implemented.

Before implementing deletion, resolve owned-workspace handling, last-owner restrictions, retained billing/usage records, external-provider data, recovery or grace periods, and any identity-verification requirement. Account deletion must not implicitly establish a policy for deleting shared organization data.
