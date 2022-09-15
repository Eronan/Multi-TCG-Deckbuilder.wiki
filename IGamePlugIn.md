**[IGamePlugIn](https://github.com/Eronan/Multi-TCG-Deckbuilder/blob/master/IGamePlugInBase/IGamePlugIn.cs)** combines all the Data for a Game Plug-In.

# Definition
Type: Interface<br/>Namespace: IGamePlugInBase<br/>Assembly: IGamePlugInBase.dll

# Properties
These are used by Applications to grab details and information from your inherited Class.
<table>
<tr>
<th>Property Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>string</td>
<td>A Short Name for your Game. This is used for saving Deck Files.</td>
</tr>
<tr>
<td>Long Name</td>
<td>string</td>
<td>A Long Name for your Game. This is displayed to the user via the Load Plug-In.</td>
</tr>
<tr>
<td>IconImage</td>
<td>byte[]</td>
<td>The Image that shows up when the user is selecting a Plug-In to Open.</td>
</tr>
<tr>
<td>AboutInformation</td>
<td>string</td>
<td>Text that tells the user about the Plug-In. Should also specify where new releases can be found.</td>
</tr>
<tr>
<td>Formats</td>
<td>IEnumerable<[[IFormat]]></td>
<td>A List of Game Formats that the Game Plug-In Supports. An example would be Standard or Commander in Magic the Gathering.</td>
</tr>
<tr>
<td>Downloader</td>
<td>[[IDownloader]]?</td>
<td>Optional, can be set to null. It specifies what Files need to be downloaded, and the URL which users can open up to Download the Plug-In.</td>
</tr>
<tr>
<td>ImportMenus</td>
<td>IEnumerable<[[IImportMenuItem]]></td>
<td>A List of Import Functions that allows the Application to Open another File Format.</td>
</tr>
<tr>
<td>ExportMenus</td>
<td>IEnumerable<[[IExportMenuItem]]></td>
<td>A List of Export Functions that allows the Application to Save to other File Formats.</td>
</tr>
</table>

# General Standards
* You should only have 1 Class that interfaces IGamePlugIn per Assembly (DLL). As your Assembly should only support 1 Game.
* Image Icons can be defined as Resources for the DLL or loaded from a Relative Path but must be loaded into a Byte Array. Having it defined in Resources is recommended as your user will need to download less files overall.
* All Formats in the Format List should be defined and working completely before a full or public release.
