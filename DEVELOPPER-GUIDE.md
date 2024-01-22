## DEVELOPPER GUIDE

### Package management

#### How to export files into consumer packages build directory

TODO

### UI

#### How to add a button in the UI

##### Intro

The UI is just an interface which will send actions to the action manager. In that way, we can launch the same action from different part of the interface without duplicating code.
To add a new functionality in the VTX interface, we will start to create the action which will call the real functionality, and then call this action from the UI.

##### Create an action

Actions are splitted in different files depending of what they do.
All the actions files are in src/action .

An action is a class inherited from BaseAction and composed by at least 2 functions :
The constructor where you can set the parameters needed for the action.
An override of the `void execute()` method to call your functionality.

```cpp
class MyNewAction : public BaseAction
{
  public:
	explicit MyNewAction( const ParamType & p_param ) : _param( p_param )
	{
		// If the action modify the scene, add the ACTION_TAG::MODIFY_SCENE tag.
		_tag = ACTION_TAG( _tag | ACTION_TAG::MODIFY_SCENE );
	}

	virtual void execute() override
	{
		// Do your action here.
	};

  private:
	const ParamType & p_param;
};
```

##### Add an option in the main menu

First, you have to decide where you want to add your functionality. The main menu is splitted in tabs, which are splitted in blocks.
- Main for main actions.
  - File : Save/Load files
  - Window : Open the different windows of the software
- Visualization for actions linked to visualization
  - Camera : Camera actions
  - Viewpoints : Viewpoint management
  - Object Visibility : Toggle visibilities of specific kind of object
  - Selection action : Actions on selection
  - Representation : Representation management
  - Render Effect : Render effect management
  - Snapshot : Taking snapshot
  - Window : Windows linked to the visualization mode.
- Tools for actions linked to molecule analysis or other works on molecules.
  - Various tools.
  
Once you decide in which block you want to add your button, you will found the right class at "src/ui/widget/main_menu/[tab]/[block].hpp" with [tab] and [block] corresponding to the tab name and the block name from the list above.

In the [block].hpp file, you will have to declare your button `MenuToolButtonWidget * _functionalityButton	 = nullptr;`
and the method called when your button will be clicked `void _functionalityAction() const;`

In the [block].cpp file, you will need to :
Go to the "_setupUi" method to instantiate your button and add it in the layout :
```cpp
// Instantiate your button. The given name is for debug only
_functionalityButton = WidgetFactory::get().instantiateWidget<MenuToolButtonWidget>( this, "buttonName" );

// Set button display. Orientation define the position of the icon related to the text.
_functionalityButton->setData( "DisplayedActionName", ":/sprite/action_icon.png", Qt::Orientation::Horizontal );

// Add the button in the layout. "columnPos" correspond to the column index where the button has to be pushed.
pushButton( *_functionalityButton, columnPos );
```

Then you have to connect the "trigger" action of the button to the _functionalityAction() method :
```cpp
_functionalityButton->setTriggerAction( this, &BlockWidget::_functionalityAction );
```

And you have to implement the _functionalityAction to call the Action you create :
```cpp
void BlockWidget::_functionalityAction() const
{
	VTX_ACTION<App::Action::Namespace::MyNewAction>( params );
}
```

##### Add a shortcut

Shortcuts which can be triggered from everywhere in the software are called from the VTX::UI::MainWindow class.

First you have to add the method which will call your action :
src/ui/main_window.hpp
```cpp
void _onShortcutFunctionality() const;
```

src/ui/main_window.cpp
```cpp
void MainWindow::_onShortcutFunctionality() const
{
	VTX_ACTION<new App::Action::Namespace::MyNewAction>(params); 
}
```

Then you can add a your shortcut in the _setupSlots() method like that :
```cpp
// Replace Ctrl+N by your own shortcut
// the "tr" function is a qt function which will translate the text in parameter.
connect( new QShortcut( QKeySequence( tr( "Ctrl+N" ) ), this ),
				 &QShortcut::activated,
				 this,
				 &MainWindow::_onShortcutFunctionality;
```

See Userguide/shortcut to check the shortcuts already used in VTX.