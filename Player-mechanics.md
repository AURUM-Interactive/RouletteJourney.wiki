## Health
This section covers how the player health system works and other scripts should interact with the _PlayerMain_ script.
### Description
Health is tracked by a public integer in the _PlayerMain_ script. This variable is read-only and should not be changed directly by other scripts, if for example another script wants the player to take damage, it should call the _TakeDamage()_ method in the _PlayerMain_ script to lower the players health, thereby maintaining encapsulation.
### Methods for affecting health
_PlayerMain_:
**void TakeDamage(int damageAmount)**
Decreases the health value by _damageAmount_.

## Mana
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse posuere erat ut purus accumsan, eget porta eros vulputate. Nunc posuere congue est, in luctus magna tincidunt sed. Nullam at nisi a sem tincidunt luctus. Etiam accumsan mauris vitae turpis condimentum pulvinar sed porta urna. Suspendisse consectetur magna ac dolor imperdiet, id imperdiet turpis aliquam. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Sed non blandit nisl. Etiam a ullamcorper sapien. Mauris iaculis nulla sem, vitae ultrices ex scelerisque quis. Pellentesque quis dictum quam. Integer at tellus vel nunc aliquet scelerisque. Etiam vitae dui purus.
## Poker chip currency
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse posuere erat ut purus accumsan, eget porta eros vulputate. Nunc posuere congue est, in luctus magna tincidunt sed. Nullam at nisi a sem tincidunt luctus. Etiam accumsan mauris vitae turpis condimentum pulvinar sed porta urna. Suspendisse consectetur magna ac dolor imperdiet, id imperdiet turpis aliquam. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Sed non blandit nisl. Etiam a ullamcorper sapien. Mauris iaculis nulla sem, vitae ultrices ex scelerisque quis. Pellentesque quis dictum quam. Integer at tellus vel nunc aliquet scelerisque. Etiam vitae dui purus.