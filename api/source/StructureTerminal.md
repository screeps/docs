# StructureTerminal

<img src="img/terminal.png" alt="" align="right" />

Sends any resources to a Terminal in another room. The destination Terminal can belong to any player. 
Each transaction requires additional energy (regardless of the transfer resource type) that can be 
calculated using [`Game.market.calcTransactionCost`](#Game.market.calcTransactionCost) method. 
For example, sending 1000 mineral units from W0N0 to W10N5 will consume 284 energy units. 
You can track your incoming and outgoing transactions using the [`Game.market`](#Game.market) object. 
Only one Terminal per room is allowed that can be addressed by [`Room.terminal`](#Room.terminal) property.

Terminals in rooms that share a side can always trade with each other. Transfers and market deals between other rooms
need a chain of active [terminal nodes](#StructureTerminalNode) connecting the rooms. Use
[`Game.map.hasTerminalConnection`](#Game.map.hasTerminalConnection) to check it. Connectivity is determined at the
start of each tick and does not change until the next tick, even if nodes are destroyed or activated in the meantime.
The route of the node chain does not affect the transfer cost: it depends only on the linear distance between the rooms.

Terminals are used in the [Market system](/market.html).

<table class="table gameplay-info">
    <tbody>
    <tr>
        <td colspan="2"><strong>Controller level</strong></td>
    </tr>
    <tr>
        <td>1-5</td>
        <td>—</td>
    </tr>
    <tr>
        <td>6-8</td>
        <td>1 terminal</td>
    </tr>
    <tr>
        <td><strong>Cost</strong></td>
        <td>100,000</td>
    </tr>
    <tr>
        <td><strong>Hits</strong></td>
        <td>3,000</td>
    </tr>
    <tr>
        <td><strong>Capacity</strong></td>
        <td>300,000</td>
    </tr>
    <tr>
        <td><strong>Cooldown on send</strong></td>
        <td>10 ticks</td>
    </tr>
    </tbody>
</table> 

{% page inherited/OwnedStructure.md %}

{% api_property cooldown 'number' %}

The remaining amount of ticks while this terminal cannot be used to make [`StructureTerminal.send`](#StructureTerminal.send) or [`Game.market.deal`](#Game.market.deal) calls.


{% api_property store '<a href="#Store">Store</a>' %}

A [`Store`](#Store) object that contains cargo of this structure.


{% api_property storeCapacity 'number' '{"deprecated": true}' %}
                                                                              
An alias for [`.store.getCapacity()`](#Store.getCapacity).

{% api_method send 'resourceType, amount, destination, [description]' A %}

```javascript
Game.rooms['W1N1'].terminal.send(RESOURCE_UTRIUM, 100, 'W2N3',
	'trade contract #1');
```

```javascript
// W1N1 and W2N1 share a side, so they are always connected
Game.rooms['W1N1'].terminal.send(RESOURCE_UTRIUM, 100, 'W2N1');

// distant rooms need a chain of active terminal nodes between them
if(Game.map.hasTerminalConnection('W1N1', 'W5N3')) {
    Game.rooms['W1N1'].terminal.send(RESOURCE_UTRIUM, 100, 'W5N3');
}
```

```javascript
// The cost does not depend on the route of the node chain. Sending 1000 units
// from W1N1 to W3N1 costs 65 energy even when the chain makes a detour around W2N1.
Game.market.calcTransactionCost(1000, 'W1N1', 'W3N1'); // 65
```

Sends resource to a Terminal in another room with the specified name. The destination room has to be connected to the
terminal's room in the current tick, see [`Game.map.hasTerminalConnection`](#Game.map.hasTerminalConnection). The
destination Terminal is not checked when the method is called: if the destination room has no Terminal, nothing is sent.

{% api_method_params %}
resourceType : string
One of the <code>RESOURCE_*</code> constants.
===
amount : number
The amount of resources to be sent.
===
destination : string
The name of the target room. You don't have to gain visibility in this room.
===
description (optional) : string
The description of the transaction. It is visible to the recipient. The maximum length is 100 characters.
{% endapi_method_params %}


### Return value

One of the following codes:
{% api_return_codes %}
OK | The operation has been scheduled successfully.
ERR_NOT_OWNER | You are not the owner of this structure.
ERR_NOT_ENOUGH_RESOURCES | The structure does not have the required amount of resources.
ERR_INVALID_ARGS | The arguments provided are incorrect.
ERR_TIRED | The terminal is still cooling down. 
ERR_NO_PATH | The destination room is not connected to this terminal's room in this tick.
{% endapi_return_codes %}

