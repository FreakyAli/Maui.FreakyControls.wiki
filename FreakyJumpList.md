## Properties
_**IAlphabetProvider AlphabetProvider (Type: IAlphabetProvider, Default: null)**_: Gets or sets an instance of the IAlphabetProvider interface responsible for providing the alphabet characters for the jump list.

_**bool HasHapticFeedback (Type: bool, Default: false):**_ Gets or sets whether haptic feedback is enabled when interacting with the jump list.

_**float CharacterSize (Type: float, Default: 40.0f):**_ Gets or sets the height of characters in pixels within the jump list.

_**string SelectedCharacter (Type: string, Default: string.Empty):**_ Gets or sets the currently selected character in the jump list.

_**Color SelectedCharacterColor (Type: Color, Default: Colors.Black):**_ Gets or sets the color of the selected character in the jump list.

_**Color CharacterColor (Type: Color, Default: Colors.Black):**_ Gets or sets the color of characters in the jump list.

## Events
_**event EventHandler<FreakyCharacterChangedEventArgs> SelectedCharacterChanged:**_ Occurs when the user selects a new character in the jump list.