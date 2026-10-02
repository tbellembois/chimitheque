![warning](https://icons.getbootstrap.com/assets/icons/exclamation-triangle.svg) SITE UNDER CONSTRUCTION - THE CURRENT CHIMITHEQUE APPLICATION IS HERE: <https://github.com/tbellembois/gochimitheque>

![logo](./media/chimitheque_logo.svg)

# Chimithèque

Open source chemical product, biological reagent and lab consumables management application.

The project was started in 2015 and moved to Github in 2017.

It is released under the [GPL v3 License](LICENSE).

## Team

- project leader: Delphine Pitrat - ENS-Lyon (delphine[dot]pitrat[at]ens-lyon[dot]fr)
- developper: Thomas Bellembois (thomas[dot]bellembois[at]proton[dot]me)
- ENS Lyon Chemical lab: specifications, tests

## Contributors

- Elodie Goy (ENS Lyon, former project leader)
- Serges Torres (ENS Lyon, first study and specifications)
- Sandrine Breteau (ENS Lyon, specifications and tests)
- Anouk Bedino (ENS Lyon, specifications and tests)
- Benjamin Gillet (ENS Lyon, specifications and tests)
- Gilles Chatelain (ENS Lyon, specifications and tests)
- Odile Coulombel (ENS Lyon, specifications)
- Loïs Taulelle (ENS Lyon, license)
- Laure-Lise Chapellet (ENS Lyon, specifications and tests)
- Antoine Gallavardin (IRSTEA, tests)
- Julien Devemy (UCA, specifications and tests)

## Project components

<p align="center">
    <img src="./media/rust_logo.svg" width="50px" />
</p>

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_utils](https://github.com/tbellembois/chimitheque_utils): chemical utilities to manipulate CAS/EC numbers and formulas. ![rust](https://github.com/tbellembois/chimitheque_utils/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_types](https://github.com/tbellembois/chimitheque_types): types used and shared in the project. ![rust](https://github.com/tbellembois/chimitheque_types/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_traits](https://github.com/tbellembois/chimitheque_traits): traits used and shared in the project. ![rust](https://github.com/tbellembois/chimitheque_traits/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_defines](https://github.com/tbellembois/chimitheque_defines): const, regex used and shared in the project. ![rust](https://github.com/tbellembois/chimitheque_defines/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_db](https://github.com/tbellembois/chimitheque_db): sqlite database interface. ![rust](https://github.com/tbellembois/chimitheque_db/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_back](https://github.com/tbellembois/chimitheque_back): full REST application API. ![rust](https://github.com/tbellembois/chimitheque_back/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_people_keycloak_exporter](https://github.com/tbellembois/chimitheque_people_keycloak_exporter): exports chimitheque v2.0.8 users into a JSON compatible [Keycloak](https://www.keycloak.org/) format. ![rust](https://github.com/tbellembois/chimitheque_people_keycloak_exporter/actions/workflows/rust.yml/badge.svg)

![](https://icons.getbootstrap.com/assets/icons/arrow-right.svg) [chimitheque_pubchem](https://github.com/tbellembois/chimitheque_pubchem): [PubChem](https://pubchem.ncbi.nlm.nih.gov/) search and import library. ![rust](https://github.com/tbellembois/chimitheque_pubchem/actions/workflows/rust.yml/badge.svg)

## Coding conventions

- lint: `cargo clippy` configuration is in `lib.rs` file of each project.
- test coverage: `cargo +nightly tarpaulin --rustflags="-C opt-level=0" --verbose --all-features --workspace --timeout 120 --out lcov --output-dir ./target/coverage`
- unused crates: `cargo machete --fix`

## AI usage

Chimithèque is developped by humans.

AI is used only:
- to generate test cases
- to help finding flaws in the code 
- to help writing documentation