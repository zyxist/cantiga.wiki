You can extend Cantiga with the standard bundle mechanism offered by Symfony framework. Such customizations do not require anything extra, apart of following default Symfony rules and conventions.

However, you might be interested in providing the features only for certain projects. This is where modules come to play. In Cantiga, module is technically a simple label. The `Project` entity carries information which modules are active for a particular project, and the code can make use of that knowledge by activating or hiding certain functionality.

To create a module, you simply register the module label in `Modules` class:

	class MyCustomBundle extends Bundle
	{
		public function boot()
		{
			Modules::registerModule('custom', 'Custom module');
		}
	}

That's all. If you go to the project management panel, you will see your module available to choose in the project editor. Now you have to add some functionality that depends on the presence of this module. Obtain the `Project` entity, then call `supportsModule()` method to ask for a particular module:

    // assume you are in the project-aware controller
    $project = $this->getActiveProject();
    if ($project->supportsModule('custom')) {
        doSomething();
    }

If you are using the extension point mechanism, it comes with a module support. You can create an extension point filter that finds only those services that belong to a particular module:

    // assume you are in the project-aware controller
    $extensions = $this->getExtensionPoints()->findImplementations(
        self::MY_EXTENSION_POINT,
        $this->getExtensionPointFilter()
    );

At any point, you can call `withModules()` method on `ExtensionPointFilter` object to register any additional modules, or if you wish to create the filter from scratch.

Finally, if you register new project settings during project creation, you can add the module name to them. In this way, these settings won't show up in the project settings editor, if the given module is not active:

	public function onProjectCreated(ProjectCreatedEvent $event)
	{
		$settings = $event->getSettings();
		$settings->create(new Setting(FooSettings::SETTING_NAME, 'Setting name', 'my-module', 0, Setting::TYPE_BOOLEAN));
	}