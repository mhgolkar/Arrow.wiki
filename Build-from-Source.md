Arrow is open-source and developed using [Godot Engine](https://godotengine.org/)
(^ 3.2.3  *Standard Version*.)

You are free to use Godot editor to customize and re-build (export) Arrow as you wish.

The export process of Godot Engine is pretty easy and straightforward.

The official comprehensive Godot documentation shows you how:

[Exporting Godot Projects](https://docs.godotengine.org/en/stable/getting_started/step_by_step/exporting.html).

Arrow settings are in the `./scripts/settings.gd` file, you may change defaults there before exporting.

<!--
*since v1.0.1 there is a preference for switching the save data format*

## Things You may Customize


### Using `.Json` as Default Project File format
**More VCS Friendliness**

Besides exporting projects as `.json` and using them in version control,
There is a way to make Arrow save project files formatted as text/json by default.

Head to `./scripts/settings.gd` and find the following line:

```GDScript
const USE_JSON_FOR_PROJECT_FILES = false #...
```

then set it to `true`.

> The project files will keep the same `.arrow-project` extension but are actually `json`.

> This feature is planed to be a `Preference` (GUI) in the next releases.

> CAUTION!  
> *Arrow v1.0.0* handles only one project file format,
> so if you have projects already listed and intend to switch from binary to `.json`,
> first export your projects as `.json` so you can re-import them later.
> Opening listed projects of another format in the v1.0.0 makes the app crash
> so remove them from the list. It will auto-detect with no problem in the next versions.  

-->