# Installation using Visual Studio

1. Clone the repository

```
git clone https://github.com/werdhaihai/AtlasReaper.git
```

2. Open the solution, `AtlasReaper.sln`, in Visual Studio

3. Go to `Tools -> NuGet Package Manager -> Package Manager Console` to open the NuGet console and enter the following to install dependencies.

```
Install-Package Fody
Install-Package Costura.Fody
Install-Package Newtonsoft.Json
Install-Package CommandLineParser
```

4. After the packages are installed, build the project as Release. Go to `Build -> Build Solution`.

Jump To:
- [Confluence](./Confluence)
- [Jira](./Jira)
- [Home](./Home)
