<h2>Simple</h2>
<h3>Simple Square</h3>

Make a simple square.

<details>
    <summary>Syntax</summary>
    <pre>[make] [a] square of %itemstack% [named %-string%] (for|to) %players%</pre>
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
            <td>1.0</td>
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
    <pre>[make] [a] circle of %itemstack% [named %-string%] (for|to) %players%</pre>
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
            <td>1.0</td>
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
    <pre>[make] row %integer% of %itemstack% [named %-string%] (for|to) %players%</pre>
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
            <td>1.0</td>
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
    <pre>[make] column %integer% of %itemstack% [named %-string%] (for|to) %players%</pre>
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
            <td>1.0</td>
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
    <pre>[make] drag from %itemstack% to %itemstack% in (square|cicrle|(column|row) %integer%) [(named %-string%|from [name] %-string% to %-string%)] [[for] %-integer% time[s]] [round trip] [with %-timespan% cooldown [between animations]] (for|to) %players%</pre>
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
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>