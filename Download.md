# All available [releases are here](/asiadigitalprivacy/pseudorouter/releases)

### SHA256 checksum checking:

    sha256sum -c SHA256SUMS

### GPG signature checking:

    gpg2 --keyserver keys.gnupg.net --recv-keys 8D6B8CEC6B4B8F71
    gpg2 --verify pseudorouter-0.1.img.sig

### PseudoRouter singing GPG key and fingerprint checking:
    
    gpg2 --list-key --fingerprint support@asiadigitalprivacy.net

output **must** be:

    pub   4096R/6B4B8F71 2015-07-05 [expires: 2025-07-02]
          Key fingerprint = AFE1 43B2 4CC5 DE42 CB68  F536 8D6B 8CEC 6B4B 8F71
    uid       [ unknown] Asia Digital Privacy Signing Key <support@asiadigitalprivacy.net>
    sub   4096R/A6B52CFB 2015-07-05 [expires: 2025-07-02]

