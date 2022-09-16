**[IDeckBuilderService](https://github.com/Eronan/Multi-TCG-Deckbuilder/blob/master/IGamePlugInBase/IFormat.cs)** is an interface that defines the ruels for deckbuilding within a Format.

# Definitions
Type: Interface<br/>Namespace: IGamePlugInBase<br/>Assembly: IGamePlugInBase.dll

# Properties
<table>
<tr>
<th>Property Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>CardList</td>
<td>IEnumerable<[[DeckBuilderCardArt]]></td>
<td>A list of cards available to the Format.</td>
</tr>
<tr>
<td>SearchFields</td>
<td>IEnuemrable<[[SearchField]]></td>
<td>A list of fields with which can be accessed via Advanced Search in the Window.</td>
</tr>
</table>

# Methods
## IDeckBuilderService.InitializeService()
### Definitions
Initializes the necessary variables for the Service, when the Format and DeckBuilder is opened by the Window. Typically the CardList (and maybe SearchField) which takes a long time to load and is best left until it is only needed.

### Exceptions
[[PlugInFilesMissingException]]

### General Standards
While this Method can be left empty. It is best to initialize a Card List in this method rather than when the Game or Format is initialized and created. This is because it can cause lag within the Deck Builder Application when multiple Plug-Ins are attempting to load their large Card Lists at the same time. As such, perform initializations of the CardList in this Method when it is only strictly necessary.

## IDeckBuilderService.ValidateMaximum([[DeckBuilderCard]], Dictionary<string, IEnumerable<[[DeckBuilderCard]]>>)
### Definitions
Determines whether a card has reached the maximum copies it is allowed across the whole Decklist. It is only checked when a card is about to be added to the Decklist. It is not called when a card is moved between Decklists nor when saving the Decklist.

### Parameters

### Returns

### General Standards