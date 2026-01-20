# Welcome to mle-SoXt!

>[!Note]
>
> This project is no longer supported and will soon be removed from this organization.
> Please see the https://github.com/magic-lantern-studio/SoXt project instead for current support for this library.

mle-SoXt is a Linux/Unix Xt GUI library for Coin3D, a high-level, retained-mode toolkit for effective 3D graphics development. mle-SoXt is derived from SoXt v1.3.0 with modifications made to support the WizzerWorks Magic Lantern projects.

mle-SoXt is Free Software, published under the [BSD 3-clause license](http://opensource.org/licenses/BSD-3-Clause).

## Coin3D Licensing

From 1998 to 2011 Coin3D was developed and maintained by Systems in Motion (SIM), later renamed to Kongsberg SIM, later merged into the parent company Kongsberg Oil & Gas Technologies (Kongsberg). During this period Coin3D was available under a dual licensing scheme, offering the choice between GPL or a Professional Edition License. Mid-2011, Kongsberg decided to end Coin3D as a commercial product due to diminishing demand and changing business focus. As a service to the user community Kongsberg re-licensed Coin3D under the BSD 3-clause license.

The current Coin3D software has been moved to Github at https://github.com/coin3d.

## Wizzer Works Offering
This project was created to provide a working version of SoXt that is compatible with the Wizzer Works Magic Lantern project. Future versions of Magic Lantern will target [soxt which is now hosted on Github](https://github.com/coin3d/soxt).

This version of SoXt should work independently of Magic Lantern and may be used for projects that are not related to the Wizzer Works technology. The ***master*** branch is the original source obtained from the Github web site. The ***magiclantern*** branch contains the modifications made to support Magic Lantern. The modifications are documented at [Coin 3.1.3 Modifications](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-3.1.3-Modifications).

## Build Environment
This library is dependent on the [mle-coin3d](https://github.com/coin3d/mle-coin3d) project. Please build and install that project prior to building SoXt.

mle-SoXt is built using Linux/Unix Autoconf tools. It is maintained and tested on the Ubuntu 14.04 LTS 64-bit platform, although it should build for other Linux distributons.

For information on how to build Coin3D-SoXt:

* [[SoXt Build Environment]]
