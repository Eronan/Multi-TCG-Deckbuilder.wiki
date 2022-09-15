**[IFormat](https://github.com/Eronan/Multi-TCG-Deckbuilder/blob/master/IGamePlugInBase/IFormat.cs)** is an interface that defines the deckbuilding a information for a Game's Format.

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
<td>Name</td>
<td>string</td>
<td>A Short Name for your Format. This is used for saving Deck Files.</td>
</tr>
<tr>
<td>Long Name</td>
<td>string</td>
<td>A Long Name for your Format. This is displayed to the user via the Load Plug-In.</td>
</tr>
<tr>
<td>Icon</td>
<td>byte[]</td>
<td>The Image that shows up when the user is selecting a Format to Open.</td>
</tr>
<tr>
<td>Description</td>
<td>string</td>
<td>A description of the Format that is displayed in the Load Plug-In window. Basic differences should be explained here.</td>
</tr>
<tr>
<td>Decks</td>
<td>IEnumerable<[[IDeck]]></td>
<td>A list of Decks that a Format's Decklist should include. (e.g. Main Deck/Extra Deck/Side Deck from Yu-Gi-Oh!, or Main Deck/Side Deck from Magic)</td>
</tr>
<tr>
<td>DeckBuilderService</td>
<td>[[IDeckBuilderService]]</td>
<td>An interface that defines the functions for a Format's Deckbuilding Rules. If you don't wish to add any rules for the Plug-In, it can be ignored. However, this will allow the creation of illegal decks when ignored.</td>
</tr>
</table>

# General Standards
* Your Plug-In should contain 10 Formats at maximum. For complicated deck-building rules that are based around a choice chosen before building a deck (e.g. Cardfight Vanguard's Clan Fight Rules), it can be done by being creative with the DeckBuilderService (e.g. A Binary Value is used to check whether all cards in a Deck match that value).
* You must have at least 1 Deck defined in the Format otherwise, it will be considered a Format that hasn't been implemented.
* Image Icons can be defined as Resources for the DLL or loaded from a Relative Path but must be loaded into a Byte Array. Having it defined in Resources is recommended as your user will need to download less files overall.