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
`card` [[DeckBuilderCard]]

The card that is being added to the Decklist for the Format.

`decks` Dictionary<string, IEnumerable<[[DeckBuilderCard]]>>

The current decklist before the card has been added.

### Returns
Boolean

True if the Card has reached the maximum allowable copies (won't be added). False if it can still be added.

### General Standards
This method is used for verifying that a card has reached its maximum allowable copies. It should avoid iterating through the 'decks' parameter more than once. However, it can be done if necessary but attempt to limit it to the least iterations possible so that the user is not impacted by lag whenever they attempt to add a card to the Deck.