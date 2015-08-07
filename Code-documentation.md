## Important Code entities

* Entry methods (main methods)
 * These are methods where the control flow of the plugin starts. It's good to read them to get a sense of how all the supported use cases are instantiated. Reading both Eclipse and IJ entry methods gives you a good sense of the common concepts
  * IntelliJ: recording is performed on a per project basis (an opened instance of IJ has only one project)
    * entry point: _COPEComponent.projectOpened()_
  * Eclipse: recording is performed on a per workspace basis (an opened instance of Eclipse has multiple projects)
    * entry point: _COPEPlugin.start()_ which then calls _StartPluginUIJob.runInUIThread()_

## Features

* Plugin stored files
 * when you open a project in IJ or a workspace in Eclipse, both IJ and Eclipse spawn a new instance of the IDE over that project / workspace. This means that both IDEs have two kinds of locations: the installation location of the IDE (where the IDE stores information )

* Uninstallation
 * plugin must stop recording after a certain amount of time