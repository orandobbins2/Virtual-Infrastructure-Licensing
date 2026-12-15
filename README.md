# Virtual Infrastructure Licensing

[Open the live demo](https://raw.githack.com/orandobbins2/Virtual-Infrastructure-Licensing/main/index.html)

How much Windows Server and SQL Server licensing would a hardware refresh require after applying licenses already owned?

This Excel model compares two snapshots of the same fleet. It starts with 18 hosts and 179 virtual machines across four pools. The plan refreshes three hosts, retires three others, moves four VMs and retires eight. That leaves 171 active VMs. All names, placements, prices and entitlements are fictional.

[Download the Excel workbook](Licensing.xlsx?raw=true)

![Purchase estimate for the current and proposed fleets](Quote.png)

## What changes the purchase estimate?

| Product | Current | Proposed | Change |
| --- | ---: | ---: | ---: |
| Windows Server | $16,000 | $16,000 | $0 |
| SQL Server | $120,280 | $112,370 | −$7,910 |
| **Total** | **$136,280** | **$128,370** | **−$7,910** |

The entire reduction comes from four SQL Server retirements. The plan requires four fewer server licenses at $450 each and 94 fewer user client access licenses (CALs) at $65 each. These are estimated purchases in USD. Hardware costs and realized savings are outside the model.

### Trace the SQL change

**Guests** keeps the full inventory. **SQL** lists only the 33 VMs running SQL Server. Filter **In plan** to **0** to see the four retirements. The other 29 remain in the plan.

For example, retiring **guest-023** removes one server license and 12 user CALs from demand. That accounts for $1,230 of the reduction. Check the SQL Server and SQL user CAL rows on **Quote** to reconcile the totals.

### Why choose the more expensive edition?

On **Environments**, filter **Decision** to **Stock switch**. For **node-07** in Jade, Datacenter lists at $6,400 and Standard at $8,640. The plan uses 12 Standard packs on this host because the fleet can cover them from existing inventory.

Across the four switches, the plan uses 58 additional Standard packs already owned and needs 10 fewer Datacenter packs. Picking the cheaper list price on each host would require $48,000 in Windows purchases. Using existing stock brings that to $16,000. This $32,000 difference compares two strategies for the same proposed fleet. It is separate from the $7,910 change between snapshots.

![Four stock switches across the proposed hosts](Environments.png)

## Test a placement conflict

1. Open a copy in Excel. On **Hosts**, find **node-05**. Its planned socket and core counts are both zero.
2. On **Guests**, change **guest-001** in cell **D6** from **node-01** to **node-05**. Leave its status **Active**.
3. Check **Hosts** and **Quote**. The retired host now has an active guest, so the purchase estimate shows **HOLD**.
4. Restore **node-01** in **D6**. The planned estimate returns to **$128,370**.

Use the yellow cells on **Hosts** and **Guests** to test other changes. Adjust prices and owned quantities on **Terms** to apply the same assumptions to both snapshots.

## Calculation details and limits

- **Windows Server** uses whole 16-core packs, with at least 16 cores per occupied host and eight per processor. Standard adds a full layer for every pair of VMs, rounding up.
- **Allocation** uses the hidden **Current** and **Plan** worksheets. For each Datacenter pack limit through 64, the model tracks the fewest Standard packs needed, prices shortfalls by edition and traces the lowest-cost allocation back to each host. The sample Windows totals were cross-checked against all 262,144 edition combinations per snapshot.
- **SQL Server** uses a four-core minimum and two-core packs. Enterprise uses core licensing. Standard compares core pricing with Server + CAL per VM before deducting inventory. Each VM has a separate assumed user group.
- **Scope** assumes fixed placement within each snapshot and transferable stock. Review migration overlap, capacity, shared users, failover, mobility, discounts and applicable Microsoft licensing terms before making a purchase.
