* When updating the CV, start by updating the long academic CV.
  * TeX entrypoint at tex/academic.tex
  * Compile with `make academic`
* Once the academic CV is updated, see if this is an update that also warrants changing the short CV. Determine this based on existing headlines and entries in short CV. If uncertain ask user.
  * TeX entrypoint for short CV is tex/short.tex
  * Compile with `make short`
  * If the short CV goes over 2 pages just leave it like it is, and let the user know, so they can decide what to trim to reduce length.
* Always compile and check the results after any changes.
