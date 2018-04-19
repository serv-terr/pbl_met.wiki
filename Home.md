# Welcome to the _pbl_met_ wiki!

The _pbl_met_ is a collection of Fortran modules dealing with various aspects of micro-meteorology, designed to support the construction of meteorological processors and data analysis codes in context ranging from pollutant dispersion modelling to ecosystems ecology.

# Short description of _pbl_met_
## What is it?

_pbl_met_ is a library composed by various Fortran modules.

The purpose of _pbl_met_ is to alleviate the chore of writing meteorological processors and data processing systems, by providing routines computing or estimating the quantities commonly required in technical meteorological uses, like for example atmospheric dispersion models.

The _pbl_met_ plays a foundational role in various applications and codes (for example the SODAR-aware commercial meteorological processor and atmospheric dispersion input preparation code _ST-Me_ by [Servizi Territorio srl](http://www.serviziterritorio.it)). Open sourcing the _pbl_met_ contributes to make these codes and the data provided by them in principle understandable, open to constructive criticism and improvable to anyone willing to invest their knowledge and time.

## Library organization

_pbl_met_ is delivered as a set of Fortran modules, each dedicated to a specific theme in met processing.

Individual modules are interdependent, and then it is advisable to always download the whole library, and build it as a whole.

In this Wiki individual modules are shortly presented, along with a reference dealing with any any publicly accessible module element: check index to discover all about them.

As always happens with software, however, sources themselves are the eventual documentation.


## Fortran version and reference compilers

Modules are written in Fortran 2003 with a minor use of 2008 extensions. Most _pbl_met_ modules however comply with the simpler Fortran 95.

_pbl_met_ has been designed to be compiled using the GNU Fortran Compiler, [`gfortran`](https://gcc.gnu.org/fortran/). Compilation has been tested from `gfortran` version 4.4 and following. If you use an older version we recommend you upgrade your compiler.

Also notice the authors and maintainers of _pbl_met_ will make no specific effort to held code compatible with verson 4.4 of `gfortran` - nor to make specific effortsto breach it intentonally, to the extent possible. That said, we would like to reassure you about the fact _pbl_met_ has a relatively simple structure, being mostly composed by neat functions with few defined inputs and, in most case, a unique output.


## Support of compilers other than `gfortran`

In addition to the GNU Fortran, we support use of the Intel Fortran Compiler. The community edition of it has been used in Linux for this open-source project.

Some of the authors have successfully built _pbl_met_ with compilers from other developers/vendors. Our current impression is _pbl_met_ is quite compiler independent, but our tight time frame did not allow for a systematic test. By the way, this is an interesting volunteering area.


## License

_pbl_met_ is released under LGPL v3.0.

As such, it may be freely incorporated in both open and closed source codes without a need for explicit endorsement by Servizi Territorio srl. If you have not already done, we advise you to check carefully at [GNU Foundation](http://www.gnu.org/licenses/lgpl-3.0.html) site to discover any restriction which applies.

We'll be glad to get from you, in case you employ _pbl_met_, to let us know. We'd also appreciate your citation, in case you have used _pbl_met_ to process data for a document to be published somewhere (including of course papers on peer-reviewed journals).


## History

The actual _pb_met_ is an evolution of a former library, named PBL_MET, originally developed by [Servizi Territorio srl](http://www.serviziterritorio.it), and named from now on "the old PBL_MET". A copy of it is distributed in a directory of _pbl_met_, for completeness and historical reasons.

The old PBL_MET was been presented at the [2nd Workshop on Harmonisation within Atmospheric Dispersion Modelling for Regulatory Purposes](http://www.harmo.org/Conferences/Proceedings/complist.asp#2nd), held in Manno (Switzerland) in 1993.

For a time, the old PBL_MET was sold as a software product by Servizi Territorio srl.

The original contributors were Daniele Fraternali and Roberto Sozzi. We owe the very idea of the old PBL_MET, and contributions to the actual _pbl_met_ to them: to them, then and to the various nameless people who from time to time contribute to the "old" PBL_MET, goes our gratitude.

## And now...

Since then the library has been expanded, revised and tested to the extent possible. In 2015, a task has been undercome by Servizi Territorio srl to update the old PBL_MET, and place it in the open source.
