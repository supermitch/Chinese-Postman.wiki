If wanting to use VS17 as your IDE:

1. Clone Repo to local directory
2. (Within VS) File -> New Project [FromExistingPythonCode = True] [Name = "MyProjectName"] [Location = "MyDesiredProjectLocation"] [CreateNewSolution = True] [SolutionName = "MySolutionName"] [CreateDirectory = False] [CreateGITRepo = False] -> Next (Wizard Pops Up)
3. (Within Project from Existing Python Code Wizard) [directory = "ExistingPythonCodeDirectory"] [filter = default] [SearchPaths = "ExistingPythonCodeDirectory\chinesepostman, ExistingPythonCodeDirectory\data, ExistingPythonCodeDirectory\tests] -> Next
4. [PythonInterpreter = Default] [FileToRunWhenF5 = "main.py"] -> Next
5. [SaveProjectLocation = "MyDesiredProjectLocation"] [DetectVirtualEnvironments = True] [CustomizeProjectType = False] ->Finish
