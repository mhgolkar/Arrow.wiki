
Arrow is open-source and developed using
[Godot Engine](https://godotengine.org/)

Arrow official builds are tested and exported with the *latest stable*
standard version of Godot to the time of each Arrow release.
> For Arrow v2.0 it is *Godot 3.x.*

Exporting process of Godot Engine is pretty straightforward.
The official Godot documentation has a comprehensive guide on: 
[Exporting Godot Projects][godot-export-instruction].

Arrow has a very liberal *MIT* license which allows all users
to download, customize and share Arrow freely.
> Check out `copyright` file for more information.

You can consider [contribution] to Arrow's code as well.


## Notes

+ Arrow's hardcoded default settings are in `./scripts/settings.gd` file,
you can change them before exporting the project.
  > Some modules and nodes have their own settings as constants
  > in their respective scripts. These are *not recommended* to be altered.

+ The official browser-based (HTML-JS) runtime's source, used to export playable files,
is bundled with Arrow in `./runtimes/html-js` directory.



<!-- relative -->
[contribution]: ./contribution
<!-- absolute -->
[godot-export-instruction]: https://docs.godotengine.org/en/stable/getting_started/step_by_step/exporting.html
