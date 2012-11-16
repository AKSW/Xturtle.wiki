The editor responds to files with the file extension .ttl. They need to be located in an eclipse project. If the project does not have the Xtext nature, you will be asked whether you want to add it when first opening a turtle file. Please add it, as otherwise the core linking functionality - which you are interested in - will not be working.

Files within the same project will automatically know each other, i.e. subjects defined in one file will be visible from the other. This is NOT automatically the case for files in different projects.

## Cross project linking
A common setup will be that you have a project V1 with basic vocabulary (rdf, rdfs,...) and others you are actively working on, e.g. P1 and P2. Each project contains a .project file. If you want P1 to know the subjects defined in V1, you have to add a project reference, i.e. P1's .project file must contain
`<projects>
  <project>V1</project>
</projects>`
possibly with additional project entries. You can either edit the .project file directly or open the project's properties available in the context menu. There you choose the entry "Project References" where you can select the projects to be refernced.