Although the package can be installed directly from github using the <tt>devtools</tt> function <b>insatll_github</b>, maintaining the package on CRAN makes the package available via a system of mirrored servers all over the world and keeps the package sync with the broader R community. Here's how to take the raw repository and turn it into a CRAN ready package:

*Before starting, make sure that your R version is current or beta*

00. Checkout the development branch and make sure that all of the features have been added and update the CHANGELOG.
0. Update the DESCRIPTION file: date, version and any package dependencies  or other things that have changed.
1. Update vignettes/enaR-vignette.pdf if it has changed.
2. Use roxygen2::roxygenize('enaR') to update the NAMESPACE and the help files. 
3. *** Run <b>R CMD build --resave-data=best enaR</b> to build the package.
4. Run <b>R CMD check --as-cran enaR_xx.xx.xx</b> where "xx.xx.xx" is the current version number.
5. Make changes as needs be and repeat the previous steps depending on the issues that are reported in the check.
6. Commit all of these changes and push them to github. 
7. Once all checks are passed with no errors, warnings or notes, proceed to [[Releases]].

*** Make sure that the package gets checked with the devel version of R (http://r.research.att.com/) and on windows (https://win-builder.r-project.org/)