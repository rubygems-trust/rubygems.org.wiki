In contrast to other proposed solutions Double Signature (DS) does not jump the gun of strong encryption right from the beginning of implementation. There is a strong believe it is an overkill for the problem. See DS reasoning to discuss it. This method shifts focus from mandate trusted certificates in ruby community to a help to Rubygems.org **identifying attempts of changing gem after public version was released**. The door to build full scale identity authentication is still open with DS and can be done at second phase if practical demand exists. 

DS solution based on following principals:
* gem signature service is separate from Rubygems.org repo and handled by Trust Centre (TC) hosts;
* TC host must not have any public user accounts, just an admin;
* chance one TC is hacked low but realistic - do not trust to any TC alone;
* risk of two independent TCs are hacked at same time is practically negligible fro most users;
* gem installer can validate gem signatures from two, three and more TCs;
* gem release can be made to the public one time only. If any critical error or compromise is found gem then release can be announced as unavailable;
* once release been announced unavailable it is final state. It can not be revert back as available. Instead a new release with next version number can be made to the public.

To implement DS.
* Rubygems.org  is required to support a request for recent gem releases – an announce. Trivial change.
* Implement TC as crawler daemon that generates signatures and simple web app to display gem signatures to the public. Quite simple task if at first phase something simple as [SHA512](http://ruby-doc.org/stdlib-1.9.3/libdoc/openssl/rdoc/OpenSSL/Digest.html) is used as signature.
* Change gem installer binary that downloads signatures from TCs and validates gem before any installation actions. Also same binary may be used to check gem withdrawal requests. The most time consuming part. However if we stick just to SHA512 signature it looks like doable task in not so long time.

## How it works
### Publishing new gem release
### Installation of gem - successful
### Installation of gem - unsuccessful
### Installation of gem – with extra care
### Withdrawal of compromised gem

## Pros & Cons
### pro
* Simple implementation. First phase can be done in short time. Less coding effort and testing required from volunteers.
* Gradual approach to increase complexity and level of trust. Allows constant improvement by try /error method with minimal impact to general ruby community users.
* Flexible, non invasive architecture. Any one can sponsor a big project for TC at level of implementation he wants.

### con
* Instead of true authentication of gem code, first phase offers compromise of insurance mechanism that validates no one tamped with the public releases.

## Discussions
<BR/>[Separate gem signing from gems themselves](https://github.com/rubygems-trust/rubygems.org/issues/13)
<BR/>[PGP/GPG as a Ruby gem dependency is a non-starter](https://github.com/rubygems-trust/rubygems.org/issues/9)