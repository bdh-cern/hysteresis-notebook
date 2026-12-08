Hysteresis isn't 'applied evenly' over a cycle; i.e. if there is 3.5 G of hysteric field at the FT, the injection plateau will not also have 3.5 G.

In practice, the hysteretic field is greater at greater fields. The figure below shows how it typically varies across an SFTPRO cycle. 

This plot was made by simply subtracting the B-train signals of two cycles on either side of a SC boundary, so it's posisble that there is a second-order eddy-current effect somewhere in here as well.

![[Pasted image 20261203172007.png|908]]



# Inflection Points

- [ ] Does the inflection point at which the hysteretic field ramps up provide a useful signal for predicting the final hysteretic field? (open)

When I look at a typical SC change, the inflection happens around the same field every time, with a slight downwards trend from the period of highest hysteresis:

![[Pasted image 20261208152734.png|456]]

The criterion for an inflection point was chosen by Claude as the cycle which, when at the centre of a rolling window of some length, the spread of the hysteretic field in the window exceeds $5\sigma$ of the definitely-flat bit (from memory). Maybe this is an unstable way of selecting it as I don't expect that it is really varying over 100s of Gauss.