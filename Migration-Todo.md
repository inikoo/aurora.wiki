* Need to delete orphan OTDB

```delete OTDB  from `Order Transaction Deal Bridge` OTDB left join `Order Transaction Fact` OTF on (OTF.`Order Transaction Fact Key`=OTDB.`Order Transaction Fact Key`) where  OTF.`Order Transaction Fact Key` is null and `Store Key`=XX ; ```

``` update `Order Transaction Deal Bridge` OTDB left join `Order Transaction Fact` OTF on (OTF.`Order Transaction Fact Key`=OTDB.`Order Transaction Fact Key`)  set  `Order Transaction Deal Pinned`='Yes'  where `Current Dispatching State` not in ('In Process','Out of Stock in Basket')   and `Store Key`=XX  ; ```
