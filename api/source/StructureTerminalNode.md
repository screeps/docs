# StructureTerminalNode

<img src="img/terminalNode.png" alt="Active terminal node embedded in a wall" width="160" height="160" align="right" />

A non-player structure that relays terminal transfers. Every room of the world has one terminal node in a wall tile.

```javascript
const node = room.find(FIND_STRUCTURES, {
    filter: {structureType: STRUCTURE_TERMINAL_NODE}
})[0];
if(node && !node.isActive()) {
    const ticksToActivate = Math.ceil((node.hitsMax - node.hits) / TERMINAL_NODE_REPAIR_PER_TICK);
    console.log(`${room.name}: node regrows in ${ticksToActivate} ticks`);
}
```

```javascript
// the ruin of a destroyed node
const nodeRuin = room.find(FIND_RUINS, {
    filter: ruin => ruin.structure.structureType == STRUCTURE_TERMINAL_NODE
})[0];
```

Terminals in rooms that share a side communicate directly. Transfers and market deals between other rooms need active nodes: a room sharing a side with each of the two rooms must have an active node, and these nodes must be joined into one chain of active nodes in rooms sharing sides. Rooms that only meet at a corner are not joined. The chain may pass through any rooms, including closed rooms, whatever their walls, exits or owners. A terminal itself never joins two chains. Use [`Game.map.hasTerminalConnection`](#Game.map.hasTerminalConnection) to check whether two rooms are connected.

Connectivity is fixed for each tick: all checks in a tick use the nodes that were active at the start of the tick. A node destroyed during a tick still relays transfers until the end of that tick, and a node that becomes active during a tick starts relaying in the next one.

Creeps can damage nodes with melee and targeted ranged attacks, and towers and nukes can damage them as well. Players cannot repair, dismantle or destroy a node. Instead, a node repairs itself by `TERMINAL_NODE_REPAIR_PER_TICK` hits every tick, even in rooms without players, and stays active while damaged.

A destroyed node leaves an ordinary [ruin](#Ruin), which decays in 500 ticks. A nuke leaves no ruin. When a tick begins with neither a node nor its ruin in the room, a new node appears at a random wall tile that has a plain or swamp tile among its eight neighbors and keeps a distance of at least 3 tiles from portals, deposits, power banks, sources, minerals, controllers and keeper lairs. If the room has no such tile, the minimum distance is reduced to 2 tiles. The new node is inactive, has `TERMINAL_NODE_REPAIR_PER_TICK` hits and regrows by the same amount every tick. It becomes active when it reaches full hits, 4,999 ticks after it appears, and relays transfers from the next tick.

<table class="table gameplay-info">
    <tbody>
    <tr>
        <td><strong>Hits</strong></td>
        <td>2,000,000</td>
    </tr>
    <tr>
        <td><strong>Self-repair</strong></td>
        <td>400 hits per tick</td>
    </tr>
    <tr>
        <td><strong>Ruin decay</strong></td>
        <td>500 ticks</td>
    </tr>
    <tr>
        <td><strong>Regrowth</strong></td>
        <td>5,000 ticks from appearance to relaying transfers</td>
    </tr>
    </tbody>
</table>

{% page inherited/Structure.md %}
