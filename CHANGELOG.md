## Release [v15.1.0](https://github.com/sourcefuse/loopback4-authentication/compare/v15.0.0..v15.1.0) December 22, 2026
Welcome to the December 22, 2026 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/295) :- [feat(deps): move to loopback 8 ](https://github.com/sourcefuse/loopback4-authentication/commit/cb1912da8880285e66c0f69f7e3c630b4cc7bd07) was commited on December 21, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - bump @loopback/core to ^8.0.0, @loopback/context, @loopback/boot and
      
      - @loopback/metadata to ^9.0.0 and @loopback/rest to ^16.0.0, including the boot
      
      - and rest peer dependencies. add dev-tree overrides for @loopback/core and
      
      - @loopback/repository because loopback 8 packages still declare loopback 7
      
      - peers.
      
      - GH-295
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v15.0.0](https://github.com/sourcefuse/loopback4-authentication/compare/v14.0.2..v15.0.0) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

Clink on the above links to understand the changes in detail.
  ___

## Release [v14.0.2](https://github.com/sourcefuse/loopback4-authentication/compare/v14.0.1..v14.0.2) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [chore(deps): compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-authentication/commit/45ce19a5a393975caa144ffa447af01e022ea48e) was commited on December 3, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - move dev tooling to @loopback/build 13, eslint-config 17, testlab 9,
      
      - @types/node 22 and typescript-eslint ~8.72.2. lb-tsc compiles with typescript 7
      
      - (@typescript/native) and typescript is aliased to the typescript 6 api for
      
      - eslint.
      
      - add node 26 to engines and the ci matrix. runtime stays on loopback 7.
      
      - use optional chaining for passReqToCallback in the saml and azure ad providers
      
      - and drop two unused no-misused-promises disable comments in the bearer
      
      - provider. no behaviour change.
      
      - GH-292
      
      - BREAKING CHANGE: Yes
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/Refs 290) :- [chore(deps): bump undici to 6.29.1 to fix high advisories ](https://github.com/sourcefuse/loopback4-authentication/commit/93d1977da08161e53968a6ce162dcb0f0f96e59e) was commited on November 25, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - - Bump the root undici override from 6.28.1 to 6.29.1 in package.json
      
      -  (CVE-2026-109383, CVE-2026-109869, CVE-2026-87018).
      
      - - Apply the npm audit fix lockfile patch updates: 20 version changes, no
      
      -  downgrades. Includes node-forge 1.4.0 to 1.4.3 and undici 6.29.0 to 6.29.1
      
      -  under node-gyp.
      
      - Refs GH-290
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/287) :- [fix(strategies): return 404 for unbound or unknown strategies ](https://github.com/sourcefuse/loopback4-authentication/commit/3ac544cdf8a33396a82602100906263a099b3691) was commited on October 26, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * fix(strategies): return 404 for unbound or unknown strategies
      
      - - An unbound strategy factory or an unknown strategy name now rejects
      
      -  with HttpErrors.NotFound instead of a plain Error, so the client gets a
      
      -  404, not a 500.
      
      - - The body is a general message. The binding key no longer shows up in it.
      
      - - Add AuthErrorKeys.StrategyNotAvailable for the message.
      
      - - Add an integration test for an unbound Apple provider and an unknown
      
      -  strategy name.
      
      - GH-287
      
      - * fix(strategies): drop unneeded async from strategy factory methods
      
      - Remove `async` from the process*Factory methods in AuthStrategyProvider. None
      
      - of them awaits anything, so SonarCloud flagged them (S7503). They return the
      
      - strategy directly now. value() is still async, so an unbound factory or an
      
      - unknown strategy name still rejects with the 404.
      
      - GH-287
      
      - * chore(deps): fix high and critical advisories in the lockfile
      
      - Run npm audit fix to update brace-expansion, fast-uri, handlebars, js-yaml,
      
      - msgpack5 and proxy-addr, and move the undici override from 6.28.0 to 6.28.1. A
      
      - trivy scan for HIGH and CRITICAL findings is clean afterwards.
      
      - GH-287
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/285) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-authentication/commit/44812c20b0d883248bb334a20cbd42abbf894fd3) was commited on August 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Clears the &#34;Node.js 20 is deprecated&#34; GitHub Actions annotation by moving every
      
      - first-party action to a major that declares using: node24.
      
      - - bump actions/checkout from v4 to v5 in main.yaml, release.yaml,
      
      -  sync-docs.yaml and trivy.yaml
      
      - - bump actions/setup-node from v4 to v5 in main.yaml and release.yaml
      
      - - bump node-version from &#39;22&#39; to &#39;24&#39; in release.yaml
      
      - - drop the stale &#34;UPDATED to v4&#34; comment on the release.yaml setup-node step
      
      - - keep the main.yaml test matrix at [22, 24]; it already covers Node 24 and
      
      -  dropping 22 would reduce coverage
      
      - - leave the SHA-pinned aquasecurity/trivy-action step untouched
      
      - GH-285
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v14.0.1](https://github.com/sourcefuse/loopback4-authentication/compare/v14.0.0..v14.0.1) August 11, 2026
Welcome to the August 11, 2026 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/283) :- [chore(deps): upgrade undici fixing five security advisories ](https://github.com/sourcefuse/loopback4-authentication/commit/252c459823c5b36b237ebf3c4f209b89dfc16c60) was commited on August 11, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - upgrade undici fixing five security advisories
      
      - GH-283
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v14.0.0](https://github.com/sourcefuse/loopback4-authentication/compare/v13.1.0..v14.0.0) June 16, 2026
Welcome to the June 16, 2026 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/281) :- [refactor(chore): remove Node js 20 support ](https://github.com/sourcefuse/loopback4-authentication/commit/e945d1f97db164c245636a19dfe510900314391a) was commited on June 16, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - remove Node js 20 support
      
      - BREAKING CHANGE: yes
      
      - GH-281
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v13.1.0](https://github.com/sourcefuse/loopback4-authentication/compare/v13.0.4..v13.1.0) April 21, 2026
Welcome to the April 21, 2026 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [chore(deps): upgraded to latest dependencies ](https://github.com/sourcefuse/loopback4-authentication/commit/757a4914ec15389323bd1ff727c7825f158062b9) was commited on April 21, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - * chore(deps): upgraded to latest dependencies
      
      - * chore(deps): upgraded to latest dependencies, comment fixes
      
      - * chore(ci-cd): Change npm install to npm ci in release workflow
      
      - * chore(ci-cd): Modify npm ci command to ignore scripts
      
      - * chore(cic-cd): dummy commit for ci checks to re run
      
      - Removed a period from the description field.
      
      - ---------
      
      - Co-authored-by: Vinay Gupta &lt;vinay.gupta@sourcefuse.com&gt; Co-authored-by:
      
      - yeshamavani &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [feat(ci-cd): add trivy scan instead of synk ](https://github.com/sourcefuse/loopback4-authentication/commit/db3ae7c4e8beb843fcb75667af73835f404816c0) was commited on December 18, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - * feat(ci-cd): add trivy scan instead of synk
      
      - * corrected prettier format
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v13.0.4](https://github.com/sourcefuse/loopback4-authentication/compare/v13.0.3..v13.0.4) October 31, 2025
Welcome to the October 31, 2025 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/00) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/a38d4a1bcdad39c8fcb2f1a937647f4832596b72) was commited on October 31, 2025 by [Yesha Mavani](mailto:yesha.mavani@sourcefuse.com)
    
      - dummy
      
      - GH-00
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/fd360439a7ea30a8fb87c651a58ea3d467afa25b) was commited on October 24, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v13.0.3](https://github.com/sourcefuse/loopback4-authentication/compare/v13.0.2..v13.0.3) October 24, 2025
Welcome to the October 24, 2025 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/269) :- [fix(ci-cd): trusted publisher ](https://github.com/sourcefuse/loopback4-authentication/commit/dd5da1089dbae80964677619ada92b51aeef9805) was commited on October 24, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * fix(ci-cd): trusted publisher
      
      - changed the provenance
      
      - GH-269
      
      - * fix(ci-cd): trusted publisher
      
      - removed the override for semantic release npm
      
      - GH-269
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v13.0.1](https://github.com/sourcefuse/loopback4-authentication/compare/v13.0.0..v13.0.1) October 23, 2025
Welcome to the October 23, 2025 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/03e4c682dea1b0469af99858e6ceaea1aa86abf7) was commited on October 23, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/269) :- [fix(ci-cd): update the semantic plugins to latest ](https://github.com/sourcefuse/loopback4-authentication/commit/f8aba61da3c09feeedea22fb0315d0b20134375e) was commited on October 23, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - marked fix for patch release
      
      - GH-269
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/269) :- [chore(ci-cd): changes to publish package via trusted oidc method ](https://github.com/sourcefuse/loopback4-authentication/commit/da978ecec9867ee78b09641ed4c223791bb37f8e) was commited on October 23, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - discontinue using tokens to publish
      
      - GH-269
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v13.0.0](https://github.com/sourcefuse/loopback4-authentication/compare/v12.2.0..v13.0.0) September 8, 2025
Welcome to the September 8, 2025 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-authentication/commit/f655d6da3ca9677b3e453ae9b0d8850837afe693) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - node and loopback packages version upgrade
      
      - BREAKING CHANGE: yes
      
      - GH-265
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/539ec78e49ec1311db72a382cd5b51581316791f) was commited on January 9, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.2.0](https://github.com/sourcefuse/loopback4-authentication/compare/v12.1.1..v12.2.0) January 9, 2025
Welcome to the January 9, 2025 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [feat(middleware): export client and user authentication middlewares ](https://github.com/sourcefuse/loopback4-authentication/commit/4f8e849d64162a9d911d4ed9599eec681eb49459) was commited on January 9, 2025 by [rashisf](mailto:60036453+rashisf@users.noreply.github.com)
    
      - * feat(middleware): export client and user authentication middlewares
      
      -  256
      
      - * docs(docs): update README.md file
      
      -  256
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.1.1](https://github.com/sourcefuse/loopback4-authentication/compare/v12.1.0..v12.1.1) December 17, 2024
Welcome to the December 17, 2024 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-authentication/commit/42ca60fa21ad5bbe42defd1a39c1af68b4ac5792) was commited on December 17, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - version update
      
      -  gh-0
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/00) :- [chore(docs): update the readme file in docs folder ](https://github.com/sourcefuse/loopback4-authentication/commit/c1625fcb2f53db26641527a4c1bc2acf01b192f0) was commited on September 30, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - readme file of docs folder updated
      
      -  GH-00
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.1.0](https://github.com/sourcefuse/loopback4-authentication/compare/v12.0.2..v12.1.0) September 30, 2024
Welcome to the September 30, 2024 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [Authentication using Auth0 strategy](https://github.com/sourcefuse/loopback4-authentication/issues/244) :- [feat(provider): new strategy for auth0 ](https://github.com/sourcefuse/loopback4-authentication/commit/cd805238005f4bd0fdf2e6abff1755699bc6686f) was commited on September 30, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * feat(provider): new strategy for auth0
      
      -  passport based strategy
      
      -  GH-244
      
      - * feat(provider): new auth0 strategy
      
      -  sonar fix
      
      -  GH-244
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.0.2](https://github.com/sourcefuse/loopback4-authentication/compare/v12.0.1..v12.0.2) June 5, 2024
Welcome to the June 5, 2024 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version updates](https://github.com/sourcefuse/loopback4-authentication/issues/232) :- [revert(deps): revert sematic-release version update ](https://github.com/sourcefuse/loopback4-authentication/commit/b39276e6b5d30399730de4174c89a2c254b3b437) was commited on June 5, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - revert sematic-release version update
      
      -  GH-232
      
  
  - [loopback version updates](https://github.com/sourcefuse/loopback4-authentication/issues/232) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authentication/commit/6c66f5040d13d9669a11a9e703f09ffce45309de) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - * chore(deps): loopback version update
      
      -  loopback version update
      
      -  GH-232
      
      - * chore(deps): semantic release version update
      
      -  semantic release version update
      
      -  GH-232
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [chore(ci-cd):Update release workflow file ](https://github.com/sourcefuse/loopback4-authentication/commit/4ad30e74e72f9dbf629bd315be15d5fe390dcc81) was commited on May 14, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.0.1](https://github.com/sourcefuse/loopback4-authentication/compare/v12.0.0..v12.0.1) May 14, 2024
Welcome to the May 14, 2024 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [CI tests missing](https://github.com/sourcefuse/loopback4-authentication/issues/228) :- [fix(core): add the ci tests ](https://github.com/sourcefuse/loopback4-authentication/commit/ab4a2ef01b54dcf436d34cd1992ef02c5b58efe9) was commited on May 14, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - dummy commit for version bump
      
      -  GH-228
      
  
  - [Changelog not being generated after release ](https://github.com/sourcefuse/loopback4-authentication/issues/226) :- [chore(ci-cd): changelog step ](https://github.com/sourcefuse/loopback4-authentication/commit/3bd2a68abea4894321e51c607ae940808463037c) was commited on May 14, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - added changelog step in workflow after release
      
      -  GH-226
      
  
  - [Copy the Readme to root as well](https://github.com/sourcefuse/loopback4-authentication/issues/224) :- [docs(chore): copy the readme to root as well ](https://github.com/sourcefuse/loopback4-authentication/commit/fc856a829af4b2e6926b2ce55c008cff2d8f8fd7) was commited on May 7, 2024 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - copy the readme to root as well
      
      -  GH-224
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.2](https://github.com/sourcefuse/loopback4-authentication/compare/v9.0.1..v9.0.2) August 24, 2023
Welcome to the August 24, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback4-authentication: SAML login functionality is not working ](https://github.com/sourcefuse/loopback4-authentication/issues/177) :- [fix(provider): change order for constructor arguments in saml ](https://github.com/sourcefuse/loopback4-authentication/commit/6ce241f796eeda7f86345e338265704b1f70cc06) was commited on August 24, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - * fix(provider): changed order for constructor arguments in saml
      
      -  changed order for constructor arguments in saml
      
      -  GH-177
      
      - * fix(provider): update readme file
      
      -  update readme file
      
      -  GH-177
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/) :- [chore(backstage): add catalog-info.yaml config file ](https://github.com/sourcefuse/loopback4-authentication/commit/34971e944a9f061cbd0c746725f97250b6e17f94) was commited on August 1, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - * Add catalog-info.yaml config file
      
      - * Update catalog-info.yaml
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.1](https://github.com/sourcefuse/loopback4-authentication/compare/v9.0.0..v9.0.1) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/0) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/4d3b5e1529595b36f2108ec419f435a55d2e6fe4) was commited on July 14, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - Closes #164, #165
      
      - GH-0
      
  
  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-authentication/issues/168) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-authentication/commit/daa76fca71fb3f03632d21b9a502814199726460) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-168
      
  
  - [loopback version update](https://github.com/sourcefuse/loopback4-authentication/issues/166) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authentication/commit/c414cb1b439b5dd7adf919731646f56d66758a14) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-166
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.1](https://github.com/sourcefuse/loopback4-authentication/compare/v9.0.0..v9.0.1) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/0) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/4d3b5e1529595b36f2108ec419f435a55d2e6fe4) was commited on July 14, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - Closes #164, #165
      
      - GH-0
      
  
  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-authentication/issues/168) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-authentication/commit/daa76fca71fb3f03632d21b9a502814199726460) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-168
      
  
  - [loopback version update](https://github.com/sourcefuse/loopback4-authentication/issues/166) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authentication/commit/c414cb1b439b5dd7adf919731646f56d66758a14) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-166
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.0](https://github.com/sourcefuse/loopback4-authentication/compare/v8.0.0..v9.0.0) June 7, 2023
Welcome to the June 7, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/0) :- [](https://github.com/sourcefuse/loopback4-authentication/commit/324853beaf273e7dc9c928adbe604dfabac56398) was commited on June 7, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - as v8 is already occupied by a deprecated release earlier
      
      - BREAKING CHANGE:- End of life of node v14 and node v12
      
      - GH-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.6.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.6.0..v7.6.1) April 24, 2023
Welcome to the April 24, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-authentication/issues/157) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-authentication/commit/12c6b2383890ae69d167bb383ffc707282f51229) was commited on April 24, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-157
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.6.0](https://github.com/sourcefuse/loopback4-authentication/compare/v7.5.1..v7.6.0) April 4, 2023
Welcome to the April 4, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [Modification- Make Client Secret Non Mandatory For Public Clients (Non Blocking Changes)](https://github.com/sourcefuse/loopback4-authentication/issues/153) :- [feat(provider): make client secret non mandatory for public clients ](https://github.com/sourcefuse/loopback4-authentication/commit/039fa8cab308496a35b36f01d8acf5440d672586) was commited on April 3, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - * feat(provider): added clientType to auth client
      
      -  making client secret non mandatory for public clients
      
      -  GH-153
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.5.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.5.0..v7.5.1) March 10, 2023
Welcome to the March 10, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version update](https://github.com/sourcefuse/loopback4-authentication/issues/146) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-authentication/commit/56d4eb57a1013fad9741edd580792f3e139b6211) was commited on March 10, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-146
      
  
  - [Stale Bot missing in the repository](https://github.com/sourcefuse/loopback4-authentication/issues/144) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-authentication/commit/6d7acfb35cb3c68a7220f9a9ca8c5a52bca64488) was commited on February 27, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-144
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.5.0](https://github.com/sourcefuse/loopback4-authentication/compare/v7.4.1..v7.5.0) February 17, 2023
Welcome to the February 17, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [Correction to the changelog format](https://github.com/sourcefuse/loopback4-authentication/issues/138) :- [fix(chore): corrected the issue number ](https://github.com/sourcefuse/loopback4-authentication/commit/f5d0ad62c49dc00cbdb66ddfd9be792c1a8a8a78) was commited on February 17, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * fix(chore): corrected the issue number
      
      -  now will show correct issue description as well
      
      -  GH-138
      
      - * fix(chore): correct the changelog format
      
      -  now issue description will be visible
      
      -  GH-138
      
  
  - [Package Update : loopback4-authentication](https://github.com/sourcefuse/loopback4-authentication/issues/140) :- [fix(deps): remove all current vilnenrability of loopback4-authentication ](https://github.com/sourcefuse/loopback4-authentication/commit/5c9d259c654020091a5bcf3964dfcad39e3bbff2) was commited on February 17, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - remove all current vilnenrability of loopback4-authentication
      
      -  GH-140
      
  
  - [Add SAML passport authentication strategy](https://github.com/sourcefuse/loopback4-authentication/issues/131) :- [feat(provider): add SAML passport authentication strategy ](https://github.com/sourcefuse/loopback4-authentication/commit/80798842eabb06e1cb679905b8a4c766edf87977) was commited on February 15, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - * feat(provider): add SAML passport authentication strategy
      
      -  GH-131
      
      - * feat(provider): add SAML passport authentication strategy
      
      -  GH-131
      
      - * feat(provider): add SAML passport authentication strategy
      
      -  GH-131
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.4.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.4.0..v7.4.1) January 31, 2023
Welcome to the January 31, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/-135) :- [fix(component): include vendor files in package.json ](https://github.com/sourcefuse/loopback4-authentication/commit/756ad00bca07b9d4123c6d7c8ef52f655dd77433) was commited on January 31, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - When the package is intsalled
      
      - vendor folder should be a part of it
      
      -  GH-135
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.4.0](https://github.com/sourcefuse/loopback4-authentication/compare/v7.3.1..v7.4.0) January 30, 2023
Welcome to the January 30, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/-127) :- [fix(deps): using local folder instead of git url for passport apple ](https://github.com/sourcefuse/loopback4-authentication/commit/2c68a98f1b1771ce03eb668688253c60eeafd7ff) was commited on January 30, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - passport apple depends on vulnerable verion of jsonwebtoken
      
      - using a local folder to fix it
      
      -  GH-127
      
  
  - [](https://github.com/sourcefuse/loopback4-authentication/issues/-128) :- [feat(provider): add SAML passport authentication strategy ](https://github.com/sourcefuse/loopback4-authentication/commit/decb68a638e51ffebb213d45bb273c66d0af2feb) was commited on January 20, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - * feat(provider): add SAML strategy
      
      - * feat(provider): feat(provider): add SAML strategy
      
      - * feat(provider): feat(provider): add SAML strategy
      
      - * feat(provider): feat(provider): add SAML strategy
      
      - * feat(provider): add SAML passport authentication strategy
      
      - * feat(provider): add SAML passport authentication strategy
      
      - * feat(provider): add SAML passport authentication strategy
      
      -  GH-128
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.3.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.3.0..v7.3.1) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/-123) :- [fix(deps): solve passport-apple depending on vulnerable version of jsonwebtoken ](https://github.com/sourcefuse/loopback4-authentication/commit/8e26c92314ac4e40b0205fa0367604926d3d2c54) was commited on January 11, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - forked the passport-apple repo
      
      - changed the vulnerable version deps
      
      -  GH-123
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.3.0](https://github.com/sourcefuse/loopback4-authentication/compare/v7.2.1..v7.3.0) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-authentication. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-authentication/issues/-121) :- [feat(core): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-authentication/commit/d19b73cffb29eafb515aa1318cfb1bb0f6258899) was commited on January 11, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Using Customizable npm package to generate changelog
      
      - updated loopback packages
      
      -  GH-121
      
  
Clink on the above links to understand the changes in detail.
  ___

## [7.2.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.2.0...v7.2.1) (2022-12-05)


### Bug Fixes

* **provider:** inject USER_MODEL key to user-authentication provider ([#109](https://github.com/sourcefuse/loopback4-authentication/issues/109)) ([73d5b48](https://github.com/sourcefuse/loopback4-authentication/commit/73d5b4831196a7b57e6cd4f63a908f168e48cee9)), closes [#107](https://github.com/sourcefuse/loopback4-authentication/issues/107)

# [7.2.0](https://github.com/sourcefuse/loopback4-authentication/compare/v7.1.1...v7.2.0) (2022-11-22)


### Features

* **component:** add new binding for User model ([#108](https://github.com/sourcefuse/loopback4-authentication/issues/108)) ([c76617c](https://github.com/sourcefuse/loopback4-authentication/commit/c76617c647b167eebc20c5f06b47e39799fc9b14)), closes [#107](https://github.com/sourcefuse/loopback4-authentication/issues/107)

## [7.1.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.1.0...v7.1.1) (2022-10-31)

# [7.1.0](https://github.com/sourcefuse/loopback4-authentication/compare/v7.0.1...v7.1.0) (2022-10-14)


### Features

* **middleware:** add client and user authentication middleware ([#90](https://github.com/sourcefuse/loopback4-authentication/issues/90)) ([0e470f8](https://github.com/sourcefuse/loopback4-authentication/commit/0e470f85ad46ec96cb73111119344ad8878021b3)), closes [#32](https://github.com/sourcefuse/loopback4-authentication/issues/32)
* **provider:** strategy for Amazon Cognito OAuth ([#98](https://github.com/sourcefuse/loopback4-authentication/issues/98)) ([03b0294](https://github.com/sourcefuse/loopback4-authentication/commit/03b029447f7e3a07af2ff4835c233a0fd4502202)), closes [#97](https://github.com/sourcefuse/loopback4-authentication/issues/97)

## [7.0.1](https://github.com/sourcefuse/loopback4-authentication/compare/v7.0.0...v7.0.1) (2022-09-09)

# [7.0.0](https://github.com/sourcefuse/loopback4-authentication/compare/v6.1.5...v7.0.0) (2022-07-28)


### Bug Fixes

* **provider:** adding tokens to verify type for azure ([#92](https://github.com/sourcefuse/loopback4-authentication/issues/92)) ([f326b85](https://github.com/sourcefuse/loopback4-authentication/commit/f326b858403f434d5ec5dcf3846448b2476a9844)), closes [#91](https://github.com/sourcefuse/loopback4-authentication/issues/91)


### BREAKING CHANGES

* **provider:** changed the verify function signature

## [6.1.5](https://github.com/sourcefuse/loopback4-authentication/compare/v6.1.4...v6.1.5) (2022-07-08)

## [6.1.4](https://github.com/sourcefuse/loopback4-authentication/compare/v6.1.3...v6.1.4) (2022-06-15)

## [6.1.3](https://github.com/sourcefuse/loopback4-authentication/compare/v6.1.2...v6.1.3) (2022-06-03)


### Bug Fixes

* **component:** add mfa property to ClientAuthCode interface ([#81](https://github.com/sourcefuse/loopback4-authentication/issues/81)) ([1f13901](https://github.com/sourcefuse/loopback4-authentication/commit/1f139012dd5db3a1ac066b445856708e90808786)), closes [#69](https://github.com/sourcefuse/loopback4-authentication/issues/69)

## [6.1.2](https://github.com/sourcefuse/loopback4-authentication/compare/v6.1.1...v6.1.2) (2022-05-25)


### Bug Fixes

* **deps:** remove vulnerabilities ([#74](https://github.com/sourcefuse/loopback4-authentication/issues/74)) ([45acf67](https://github.com/sourcefuse/loopback4-authentication/commit/45acf671bf7b1b24e4c4acdc8e617949fe30b595)), closes [#73](https://github.com/sourcefuse/loopback4-authentication/issues/73) [#73](https://github.com/sourcefuse/loopback4-authentication/issues/73)

## [6.1.1](https://github.com/sourcefuse/loopback4-authentication/compare/v6.1.0...v6.1.1) (2022-05-09)


### Bug Fixes

* **provider:** minor fix in otp strategy ([#70](https://github.com/sourcefuse/loopback4-authentication/issues/70)) ([14e7ae2](https://github.com/sourcefuse/loopback4-authentication/commit/14e7ae2cae4e6aae9be99e1e547efe018716ba51)), closes [#69](https://github.com/sourcefuse/loopback4-authentication/issues/69)

# [6.1.0](https://github.com/sourcefuse/loopback4-authentication/compare/v6.0.3...v6.1.0) (2022-04-25)


### Features

* **component:** add a new strategy for otp ([#67](https://github.com/sourcefuse/loopback4-authentication/issues/67)) ([5f8cd5e](https://github.com/sourcefuse/loopback4-authentication/commit/5f8cd5e5c607a08efaf17d9248fab8ca146e393c)), closes [#69](https://github.com/sourcefuse/loopback4-authentication/issues/69) [#69](https://github.com/sourcefuse/loopback4-authentication/issues/69) [#69](https://github.com/sourcefuse/loopback4-authentication/issues/69)