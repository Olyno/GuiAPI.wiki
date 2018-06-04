<h2>Simple</h2>
<h3>Stop stuck inventory</h3>

Stop stuck or without click effect from current inventory of a player.

<details>
    <summary>Syntax</summary>
    <pre>stop (stuck inventory|without click [effect]) of %player%</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>stop stuck inventory of player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Simple Square</h3>

Make a simple square.

<details>
    <summary>Syntax</summary>
    <pre>[make] [a] square of %itemstack% [named %-string%] (for|to) %players% [without click [effect]] [[and] stuck inventory]</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>make a square of stone named "test" to player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Simple Circle</h3>

Make a simple circle.

<details>
    <summary>Syntax</summary>
    <pre>[make] [a] circle of %itemstack% [named %-string%] (for|to) %players% [without click [effect]] [[and] stuck inventory]</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>make a circle of stone named "test" to player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Simple Row</h3>
Make a simple row.

<details>
    <summary>Syntax</summary>
    <pre>[make] row %integer% of %itemstack% [named %-string%] (for|to) %players% [without click [effect]] [[and] stuck inventory]</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>make row 3 of stone named "test" to player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Simple Column</h3>
Make a simple row.

<details>
    <summary>Syntax</summary>
    <pre>[make] column %integer% of %itemstack% [named %-string%] (for|to) %players% [without click [effect]] [[and] stuck inventory]</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>make column 3 of stone named "test" to player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h2>Animations</h2>
<h3>Drag animation</h3>

Make drag items.

<details>
    <summary>Syntax</summary>
    <pre>[make] drag from %itemstack% to %itemstack% in (square|cicrle|(column|row) %integer%) [named %-string%] [[for] %-integer% time[s]] [round trip] [with %-timespan% cooldown [between animations]] (for|to) %players% [without click [effect]] [[and] stuck inventory]</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>drag from stone to dirt in square named "test" for 1 times with 1 second cooldown to player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Touch animation</h3>

Make a touch effect.

<details>
    <summary>Syntax</summary>
    <pre>[make] touch [effect] with %itemstack% [named %-string%] with (outside column|inside column|inside row|outside row|inside cross|outside cross|point) [direction] and start [from] slot %integer% [[for] %-integer% times] [round trip] [with %-timespan% cooldown [between animation[s]] (for|to) %players% [without click [effect]] [[and] stuck inventory]</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>make touch effect with stone with inside row direction and start from slot {_s} with 1 ticks cooldown to player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h2>Expressions</h2>
<h3>Clicked row</h3>

Return clicked row.

<details>
    <summary>Syntax</summary>
    <pre>[GuiAPI] clicked row</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>on inventory click:
	set {_row} to clicked row</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Clicked slot</h3>

Return clicked slot.

<details>
    <summary>Syntax</summary>
    <pre>[GuiAPI] clicked slot</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>on inventory click:
	set {_row} to clicked slot</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>0.0.1</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>