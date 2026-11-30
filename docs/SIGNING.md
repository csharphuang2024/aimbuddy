# Signing (fork)

This fork keeps a community upload keystore in `keystore/aimbuddy-release.jks` so that every CI build
(debug and release) is signed with the same certificate, and one build can update another.

- alias: `aimbuddy`, store/key password: `aimbuddy-release`
- It is public on purpose: it signs sideloaded builds from this fork only. Do not use it for a store
  listing, and do not reuse it for a different app.

Builds signed by upstream's key cannot install over these, and these cannot install over upstream's.
Pick one and stay with it.
