# Virtual Infrastructure Licensing

**Excel model for Windows Server and SQL Server purchasing decisions**

Which edition should a host use when the cheaper option would require buying more licenses? I built this workbook to connect VM placement, physical core counts and existing entitlements to a purchase estimate. The example uses **12 hosts and 107 virtual machines** across three fictional pools. All names, quantities and prices are synthetic.

[Download the Excel workbook](https://github.com/orandobbins2/Virtual-Infrastructure-Licensing/raw/refs/heads/main/Licensing.xlsx) · [View the host comparison](Environments.png)

![Purchase estimate with quantities required, owned and still needed, plus a comparison of two host allocation methods](Quote.png)

## Follow one decision

Start with **Environments → Amber → node-11**. At list price, Datacenter costs $6,400 and Standard costs $10,080. The fleet has unused Standard packs. Allocating those packs to this host frees two Datacenter packs and reduces the modeled Windows Server purchase from **$19,200 to $12,800**. The $6,400 difference is avoided purchasing in this scenario. It does not represent realized savings.

![Three environment summaries showing the selected price in green and the edition change for node-11 in amber](Environments.png)

## Try a retirement

1. Open **Licensing.xlsx** in Excel and check **Quote**. The combined purchase estimate is $53,620.
2. On **Guests**, change the status of **guest-001** from **Active** to **Retired**.
3. Return to **Quote**. Active guests fall to 106 and the estimate falls to $52,780. Check **SQL** to see which charges changed.
4. Restore **Active** to return to the starting estimate.

Change the yellow cells on **Terms** to test different unit prices or owned quantities. On **Hosts**, adjust socket and core counts to explore a hardware change.

## How the calculation works

- **Physical hosts.** The model uses whole 16-core packs per host, a minimum of 16 cores per host and eight per processor. Each additional pair of active guests requires another Standard layer. The alternative covers the host with Datacenter.
- **Allocation.** For each possible Datacenter pack limit, the hidden Allocation sheet tracks the smallest Standard requirement as it adds each host. It deducts owned packs by edition, prices nonnegative shortfalls and traces the least-cost mix back to individual hosts. The sample result was cross-checked against all 4,096 binary edition combinations.
- **SQL.** The model applies a four-core minimum to eligible active virtual machines, prices two-core packs and compares Standard against Server + CAL. It selects by guest before subtracting existing SQL stock. It assumes separate user groups for each guest.
- **Scope.** The model assumes fixed placement, one edition per host and a 64-pack calculation limit. Treat HOLD as a prompt to check inputs. Shared CAL populations, failover rights, mobility, subscription terms and discounts need separate review.

This offline example contains no macros or external data connections. It illustrates a purchasing method. Verify licensing rights against the applicable agreement before making a purchase.

