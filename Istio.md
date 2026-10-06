# Istio

https://istio.io/latest/about/service-mesh/

Most (if not all) configuration options are namespaced, but looks like applying
configuration to the namespace where Istio is deployed makes it "global". For
instance that worked with `PeerAuthentication` (setting mTLS mode); one can
overwrite "global" with namespace specific configuration.
