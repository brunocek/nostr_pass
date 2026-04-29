
# Nostr Reputation Passport (nostr_pass)

This project is a pointer to codeberg where we collaborate and develop this: https://codeberg.org/slingshotsecurity/nostr_pass

As Nostr gains traction in liberating people from centralised tech stacks and Free Cities become a possible shelter, free individuals need to have inter-community mobility, and carry their reputation and history of contributions with them, and at the same time people and communities must know detrimental facts about people in front of them before giving them trust or doing business with them. Nostr Reputation Passport (nostr_pass) comes as a platform for solutions to these problems following Nostr ethos of decentralisation and freedom of association. This is a key step in growing the Nostr mission so that it can actually cause large impact and grow free people to a size large enough that avoids being crushed. This platform supports the sovereignty of communities. The current exiting [WOT](https://github.com/nostr-wot) does not address any of this issues, it's based on NIP-07 Signer and it only measures separation in the follow graph.

Nostr_pass is a platform with two main sub-platforms: 

- Decentralised Reputation Management 
- Attributes and Dimensions Management (Reputation Resolver)

## Decentralised Reputation Management 

The decentralised reputation management platform is an extended Contacts Management platform that holds for each contact a set of scores given by the user, and scores shared by other users. The scores are given to custom attributes defined by each user. Attributes can be grouped in dimensions for multi-dimensional analysis. Scores by other users may be taken into account, multiplied by a weight that represents how much one user considers the other user a good judge of character (the weight can be negative). Different users will define different attributes, and the platform allows several ways of mapping attributes.

This platform will be fully implemented in Nostr. Data will be stored in relays. Data about people is extremely sensitive and may associate users in legal matters or compliance matters, but this aspect will be taken care by NIPs such as Encrypted Direct Messaging (DMs), NIP-29 Relay Authenticated Groups, NIP-59 Gift Wraps, NIP-90 End-to-end encrypted rooms, and NIP-32 Labelling - this project brings them to good use. Implementing this platform with Nostr Relays serving as backend keeps us on architecture and allows easier integration with other Nostr initiatives. Ideally this platform should be interoperable with CardDAV.

## Attributes and Dimensions Management (Reputation Resolver)

Maintaining attributes grouped in dimensions, mapping them to other users' definitions and performing multi-dimensional analysis is a large and complex enough problem to justify it's own single purpose platform. A variety of interpretations of reputation can manifest in this platform; a number of visualisations and decisions can be made on top of reputation scores. This platform will aid the mapping between attribute definitions and groupings done by several different users and organizations. It may be ready to be integrated with DOWs and whatever is defined by a DOW for a specific community.

The UX of this platform will include different ways of visualising the multi-dimensional reputation score so that it can be recalculated and tinkered with in a design/brainstorming phase. A score formula can be defined and versioned, so that it will be applied/tied to governance in a community. Versioned formulas on production stage may be registered in a DOW or Blockchain of choice for the community.

The architecture of this platform must be ready to receive multiple modules and integrate with data of different formats and sources and easily map data equivalences. Ultimately this would enable data enriched Nostr IDs to work as passport or a degree of citizenship/advantages/entitlements/privileges and allow reputation building and mobility - immediately expanding the reach of Nostr based initiatives. This platform would make rational discrimination possible. E.g. A city of vegans does not want to allow carnivores, but another city or hotel might allow a small number of carnivores for a period, say three months. With this model, even the definition of vegan and carnivore can be reviewed and versioned.

NIP-32 Labelling definition links [some ontologies](https://github.com/CLARIAH/awesome-humanities-ontologies), unfortunately there is no good Nostr based tool to manage ontologies, and ontological categories are not what we seek here. Ontologies sit on a meta level from this project. This architecture simplifies the problem of reputation by keeping it attribute-based. Bringing groups of people to manage attributes and rules for citizenship will be a big step in itself.

## Phases

1. Define, write and socialise the architecture. Develop and deliver web-applications and cli-applications for the attributes management and reputation management (may include an extension to an existing relay for the NIPs in scope).
2. Develop and deliver a GrapheneOS Contacts application that manages contact properties and reputation, developed and documented so that extensions and plug-ins can be created to display activity in messaging, social media and the internet.

After phase 2, the project will need adoption and feedback from the user base so that extra phases can be planned.

This project's allows full time dedication and lending a helping hand by fixing bugs and making improvements in other Nostr projects and NIPs/BIPs along the way.

## Justification

To escape surveillance capitalism and surveillance states, there are [free cities](https://free-cities.org/), charter cities and free communities initiatives appearing everywhere, and sound technologists are bringing Nostr as the tech stack (e.g. [archipelago](https://archipelago-foundation.org/)), but Nostr is not ready to enable quick use of identities across decentralised clusters of people or communities.

The urgency of this project can be seen when brilliant initiatives with the potential to disrupt Big Tech and Big Capital, such as RoadFlare (Uber on Nostr) pop up, but heated [debates over safety](https://primal.net/e/nevent1qvzqqqqqqyq3gamnwvaz7tmjv4kxz7fwv3sk6atn9e5k7qpqnc63ekrwz904sq5r3m9z3g6zp0cekjdk655tuy08wxtsgp43zkhqwdtek7) immediately follow. This project would get Nostr more mature as a stack for decentralisation.

This project is an original idea from a seasoned Computer Engineer Bruno Schroeder, please make sure you quote it.
This idea and documentation are licensed under a Creative Commons Attribution 4.0 International License (CC-BY-4.0). And the source code is licensed under the MIT License.

