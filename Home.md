### upgrade synapse

- checkout develop_tchap
- merge tag vX.Y.Z from element
- create branch tchap-v1.147.1-workaround-edu-size1
- cherry-pick tchap commits

### Tchap Customization Commit VS PR Upstream
|Tchap Commit| Element Upstream PR|Merged|
| ------------- | ------------- | ------------- |
|[copy im.vector.room.access_rules when upgrading](https://github.com/tchapgouv/synapse/commit/3e291552778b7c2420981bd47942ce29e45da89e)|https://github.com/element-hq/synapse/pull/19814||
|[Feat/msc4258 fed user dir - basic version](https://github.com/tchapgouv/synapse/commit/e846a0804a07239ee15ffb9e74dfb2e1ba59f1f2)|||
|[Fix lock retry interval bug](https://github.com/tchapgouv/synapse/commit/adaaa12ab0cac1052392089c8c36e839bb62c210)|https://github.com/element-hq/synapse/pull/19394|:white_check_mark:|
|[Add config to exclude some rooms from profile state updates](https://github.com/tchapgouv/synapse/commit/10586b36608e4b2b1837f6c276fc4476a74cb052)|Not needed anymore|
|[MAS introspection cache set to 20mn](https://github.com/tchapgouv/synapse/commit/c251b4dec0582d17f24da05713929bd4c23771f6)||
|[Release artifact for dev](https://github.com/tchapgouv/synapse/commit/7467c4165adc83dd4d84c044ca93190e88e6e4eb)||
|[activate account expiration with mas](https://github.com/tchapgouv/synapse/commit/bbc1f5135f27ad5dd6e96ff42374c76c2c82ce82)||
|[:tchap: freeze event breaks Pydantic validation when creating events](https://github.com/tchapgouv/synapse/commit/466e43f4dff070ca6928d85027a775900c6363be)|Not needed anymore - https://github.com/element-hq/synapse/pull/19547 or https://github.com/element-hq/synapse/pull/19701||:white_check_mark:|
|[Increase req body max size, cf](https://github.com/tchapgouv/synapse/commit/778444e30955ff9e814bfb28bea0e66e7f489ec9)|https://github.com/element-hq/synapse/pull/19617|:white_check_mark:|
|[msc4258 -Add Configuration for Max Search Result](https://github.com/tchapgouv/synapse/pull/11)||
|[Recreate user profile on account reactivation](https://github.com/tchapgouv/synapse/commit/c05c9dab756df809adf37f6b4e122ad9d61bb256)|https://github.com/element-hq/synapse/pull/19902|:white_check_mark:|
|[reenable docker build with custom tchap dockerfile](https://github.com/tchapgouv/synapse/commit/0075cd16f9b3df6964fbf668fabbba6e76d648e7)||