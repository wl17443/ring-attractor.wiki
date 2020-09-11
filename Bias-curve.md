Currently we're approaching to a clean bias-error curve. The network behaves well after 8e-4 noise magnitude, but before that value weird stuff happens.  

To fix that, we'll implement a new metric, fitting the first and last x seconds of the activity to a Von Mises distribution, and than taking the KL divergence between them. 