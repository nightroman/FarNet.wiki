
Vessel is the Far Manager FarNet module providing enhanced history lists
and tools for opening files, navigating to folders, invoking commands.

The name originally comes from "**V**iew/**E**dit/**S**ave/**SEL**ect history".

See the details in [README](https://github.com/nightroman/FarNet/blob/master/Vessel/README.md).

---

NuGet package [FarNet.Vessel](https://www.nuget.org/packages/FarNet.Vessel)

- [How to download and install](https://github.com/nightroman/FarNet#readme)

---

## Research history

The latest Vessel is based on prioritizing tracked items without any additional
AI involved. This approach turns out to be effective, performing better or not
than AI, depending on usage. But new ranked lists are practical in any case.

## Old "evidence map"

The following picture represents a snapshot of history records. The axis X is
list items. The axis Y is the logarithmic time (`log2(hours)`), horizontal
lines separate idle time spans. Dots are recorded uses of items.

Different items exhibit different use patterns. These patterns are taken into
account by our ranking. Note that item priorities may increase over time even
if items are not used. An item becomes more expected when its idle time
approaches its active span.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/Vessel-1.png)

## Old parametric model

The following picture is the research history. It represents training results
of the old less effective parametric model with two factors. The white area
shows the best factors.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/Vessel.gif)
