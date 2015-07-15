# Nick Miller

- [ ] -p. 3: our disagreement with Rauchhaus doesn’t hinge solely on how to deal with separation, but also whether Kargil should be coded as a war. you note this later but maybe worth flagging earlier.

- [ ] -p. 13: the three properties you suggest seem reasonable, but the dividing line between what is a plausible and implausible effect would seem to be quite vague. people like Waltz who believe strongly in nuclear deterrence and think it is near-deterministic might think an extreme result like Rauchhaus' 2.7 million risk ratio is plausible.

- [ ] -p. 19--the discussion of your choice of an informative prior doesn’t make it much clearer to me how a researcher would actually make a principled decision.

- [] -p. 23: Clearly the 90% credible intervals are radically different depending on the prior, but the risk ratios aren’t radically different and they provide weak evidence at best for any pacifying effect of nuclear weapons. or am i reading this wrong? I understand this isn’t your purpose and doesn't need to be in the paper, but I would be interested in seeing how these estimates change when Kargil is coded as a war.

# Mark Bell

- [ ]  Near the start of the paper, I wonder if it might be good to give the reader a sense of how widespread the problem of separation is in political science. The sort of thing I have in mind is attached - I produced it a few years for a project I never ended up doing anything with, so feel free to use/update it. I think something of this sort would make it clear that separation is a problem that political scientists in all subfields encounter frequently, which makes the solution you offer more important (and of course, these articles are almost certainly an underestimate of the extent of the problem, since a lot of people presumably just drop the offending variable and never mention it). 

- [ ]  You use real-world examples, so one inevitable problem is that we don't know what the true coefficient is that we're aiming for. So I wondered if you had considered also using simulations where you know the true effect you're aiming for and would therefore allow you to see how your various approaches do in recovering the true effect? For example, you could create large datasets where there is some non-infinite relationship between the variable and the outcome that you know, but such that when you draw individual smaller datasets from the larger dataset you get separation in (say) half of them. And then you can see how the different approaches do in recovering the true effect across the datasets with separation. I played around doing this a bit in a fairly unsystematic way a few years ago, and generally found that Firth logit did well, and generally performed somewhat better than the default Gelman et al approach. I assume that your priors will outperform the Firth logit when the prior is similar to the true relationship (i.e. your priors turn out to be close to the truth), but if your prior turns out to be drastically wrong, is there a point at which the Firth approach starts to be more reliable?

- [ ]  Something that might be of interest - I had an email exchange with David Firth about the Gelman approach, which he described it as "one of the worst pieces of scholarship I have ever seen". I've pasted the entire message below in case it's of interest (it seems like there may be some history of animosity between them...). He might be a good person to send the paper to for comments - I always found him friendly and responsive to emails. In particular, he objected to the fact that Gelman's approach would return a coefficient even on non-varying covariates.

- [ ] Your approach definitely seems to make sense if you are directly interested in the coefficient on the separating variable (as Nick and I were) because getting that coefficient right really matters. But I guess that quite a few researchers encountering separation are not directly interested in the coefficient on the separating variable. Instead, they would simply like to include the separating variable as a control variable, and may therefore be skeptical of spending a lot of time and space justifying a particular prior on the coefficient of one control variable. Are your recommendations in this situation still the same? I assume they are, but it might be worth stating this explicitly.

- [ ] Finally, some purely self-interested minutiae - my paper with Nick (finally) came out in print, so the full reference is Journal of Conflict Resolution 59, 1: 74-92 (Feb 2015). Thanks again for the interest and citation!

# David Firth
- [ ] The major reservation I have is with the starting point, that
the researcher /must/ incorporate some form of prior
information.  Indeed, at the end your analysis suggests to use a
whole set of different priors -- which to me simply says, why not
just report inferences based directly on the likelihood?
Probably you are unaware that there is now methodology (and
software) published for this, see [this](http://projecteuclid.org/euclid.ejs/1239716414
http://www.stat.umn.edu/geyer/gdor/).

- [ ] Your comment about Jeffreys prior in relation to the Cauchy prior
suggested by Gelman and co-authors seems to be at odds with what
they wrote in their AOAS paper (which I think was that the
Jeffreys prior does not include /enough/ prior information).
Possibly Gelman et al just got it wrong?  (There was quite a lot
else wrong with that paper, as I recall.)  

CR: It seems to me like they did. In the Obamacare example, the Cauchy(0, 2.5) prior produces large point estimates. I'm checking the conflict example now.

- [ ] But/ I was led to wonder, by your Fig 2, whether you have actually
computed the "Zorn/Jeffreys" results correctly.  From the graph
you drew there, that does not /look/ like a HPD interval!]

Interesting. I think this is just an illusion--perhaps a small difference between the density *estimate* and the HDP computed directly from the simulations. In any case, here's the code from the file `br-replication/R/illustrate-importance.R`, which seems to be correct.

		## plot posteior density and HPD for coefficients
		plot.posterior.density <- function(sims) {
		  dens <- density(sims)
		  hpd <- HPDinterval(mcmc(sims), prob = .9)
		  lo <- hpd[1]
		  hi <- hpd[2]
		  x <- dens$x[dens$x < hi & dens$x > lo]
		  y <- dens$y[dens$x < hi & dens$x > lo]
		  zeros <- rep(0, length(y))
		  polygon(c(x, rev(x)), c(y, zeros), col = "grey80", lty = 0)
		  abline(v = 0, col = "grey40")
		  lines(dens, lwd = 2)
		}

- [ ] There's apparent confusion in the paper about whether analysis is
Bayesian or not.  I don't think a Bayesian would (or should) rely
on /point estimates/, certainly not to the extent that you indicate
to be important.

Agreed. But I don't think political science is entirely comfortable with a Bayesian analysis yet, and I certainly don't think they're ready to give up point estimates. Also, We can think of the point estimates here as summaries of the posterior distribution. I think think that my point changes if we consider a different summary of the location. The conclusion also holds if we use the HDP, quantiles, or some other measure of spread.

- [ ] Page 2, I did not understand the comment that "this method does
not extend to the typical quantities of interest".  But perhaps I
am thinking of a different method.

CR: I think this is just some confusion about discipline-specific jargon. Maybe add a clarifying sentence or two.

- [ ] In the same paragraph on p2, you say that it's a problem that the
Jeffreys-prior penalty eliminates the first-order asymptotic bias
of the MLE.  The logic of that statement is unclear to me -- I
would view it as a /bonus/ that the method has a neat frequentist
interpretation, as well as producing always-finite estimates.
[Incidentally, though you could not have known differently: my
initial motivation for considering a penalty for the MLE was to
handle separation!  But by the time the 1993 paper got published,
I had concluded that actually there are better ways to handle
separation (along the lines of what has been developed since by
Charlie Geyer)  The bias-reduction property seemed interesting
regardless of that.]

CR: Interesting! I should update this section, but I'm not quite sure how yet.

- [ ] Page 4: your definition of complete separation vs quasi-complete
separation is not one that I recognise.  I think it's not
correct, as stated.  Does it agree with Albert and Anderson?

From Albert and Anderson:

complete separation: "there is a vector a that correctly allocates *all* observations to their group" (p. 3, emphasis mine).

CR: ~~But I think that Zorn 2005, Heize and Schemper 2002, and Gelman et al 2008 fail to get the terminology correct. I think what Zorn calls "quasi-complete" separation should be referred to as partial separation.~~ I get it now. Albert and Anderson define quasi-complete separation as when complete separation occurs except at a single value of x. For the binary x, this is either zero or one.



- [ ] Footnote 2 on p4 seems much more important than you seem to indicate.
Geyer's work gives a much more general view I think.

- [ ] P5, you say that quasi-complete sep is "more common".  This is
new to me.  Surely it depends on the context, the nature of the X
variables, etc.

- [ ] P5, foot: your treatment deals only with /binary/ variable s?  Or
maybe I misunderstood (sorry, I was reading very fast).

- [ ] P6, puzzling statement that the posterios is got by "Jeffreys
rule" -- did you mean Bayes rule?

- [ ] P7, I found the statement of Theorem 1 to be not precise enough.
(How large is large?  What is meant by "proportional
distributions"?  etc.)

- [ ] P11 and seq.  I think HPD interval is something of a straw man
here -- and equi-tailed intervals even more so!  If I were doing
a Bayesian analysis with a monotone likelihood, I'd want a
/one-sided/ interval rather than 2-sided.  (And then the results
probably would differ little from Geyer-style analysis?)  There's
nothing in the prior to rule out an arbitrarily large effect; and
that's what the likelihood supports more strongly than anything
else!  Putting it another way: the apparent sensitivity to prior
spec (your Thm 1) is nullified if the posterior is
summarized more sensibly through a one-sided interval.

- [ ] P13 and elsewhere; I was unsure what was the force of the word
"pools" when used in this context.

- [ ] P16 foot, item 1:  Prior spec here depends on the observed data,
which I think was something you have criticized elsewhere in the
paper?  (or maybe I was again reading too fast...sorry if so)

- [ ] P20, your comment after reporting the "2.7 million" figure seems
not entirely appropriate (ie "very different prior") -- did that
number come from someone's posterior dn?  (or was it, as I
suspect, merely an artefact of the stoppng rule used for an
iterative MLE calculation?  I have not checked the source to see.)

- [ ] P25: given the doubt raised (see above) by Fig 2, I wondered
whether the computation leading to the "Zorn" result had been
correct.  It does seem a bit surprising.

- [ ] P26, foot, and elsewhere: "choose a prior distribution to rule
out implausibly large effects".  From a Bayesian viewpoint I
would agree.  But it seems to be that the priors you study here
do /not/ do this, really.  With /enough/ data to support it, surely /any/
parameter value can become plausible in the posterior?  (at
least, that /should/ be the case!)  This relates a bit to the
above point about precision in the statement of your Theorem.
The priors you study all have support on the whole real line I
think; they do not "rule out" anything, do they?

