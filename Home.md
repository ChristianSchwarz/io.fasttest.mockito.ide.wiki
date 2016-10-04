
# AST parsing
## CheckStyle
* http://sevntu-checkstyle.github.io/checkstyle-ast-eclipse-viewer/update-site
* http://checkstyle.sourceforge.net/writingchecks.html

## Eclipse
* http://www.eclipse.org/jdt/ui/astview/
* http://help.eclipse.org/kepler/index.jsp?topic=/org.eclipse.jdt.doc.isv/guide/jdt_int_model.htm


### IDEA
* Psi/AST overview for Languages - http://confluence.jetbrains.com/display/IDEADEV/Developing+Custom+Language+Plugins+for+IntelliJ+IDEA
* PsiCookbook - http://confluence.jetbrains.com/display/IDEADEV/PSI+Cookbook
* Architectural Overview - http://confluence.jetbrains.net/display/IDEADEV/IntelliJ+IDEA+Architectural+Overview
* In essence, all of this information exists for you already within a PSI file - the root of a PSI tree - and is accessible through the JavaPsiFacade.
If you really need access to the AST nodes, then you can access this via getNode() on a PsiElement.

