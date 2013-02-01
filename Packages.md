# Signing Options

## Option 1: Signature in Archive

add a .sig file to the root of each gem archive containing the signature

(war style)

## Option 2: Concatenate Signature to Archive

add a 128 byte header to start of signed packages containing the signature

(rpm style)

## Option 3: Separate signature files

store .sig files for each RPM and download them along side gem at time of install to check locally

