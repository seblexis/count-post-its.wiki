* Issue: Cannot simply use a range of rgb values to discriminate because similar colours can also share those rgb values. Furhter, lighting can impact the rgb values and exaggerate this point.

* Solution:
  * Find the order (in terms of size) of rgb values of the colour that the user enters. 
  * Use a range to accommodate post notes that share the same colour but have different lighting.
  * Conditionally filter out the ones with a different order of rgb values WHERE the difference between the two rgb values, that are in a different order, passes a threshold.

For example, if  blob1.rgb = [217,240,90] (G > R > B), and blob2.rgb = [255, 225, 100] (R > G > B). Both of these blobs may pass the initial range check, but because:
1. they have different orders.
2. The difference between the Rgb values that are in different order (R & G) is above the significant threshold
blob1's R - G = -23
blob2's R - G = 30
Total difference is 53.

Here's an example of something that could pass both constraints (initial range-check, and the order-check):
blob3.rgb = [239,240,80] (G > R > B)
blob4.rgb = [240,239,82] (R > G > B)
(The difference is insignificant)

When the order is such that nothing is in the same place (e.g. (R > G > B) and (G > B > R)), we find the difference between all possible combinations (R-G, G-B, R-B) and run the threshold check accordingly - that is, whether each of them are above the standard threshold. 
 