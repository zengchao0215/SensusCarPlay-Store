# SensusCarPlay Vehicle Builds

A personal, unofficial Homebrew repository for a Volvo Sensus IHU 3.2 using DiPO checksum 0x0f5d5c05. Source: https://github.com/zengchao0215/SensusCarPlay-Source/tree/vehicle-0f5d5c05

The main branch is reserved for vehicle-tested releases. The dev branch contains test builds; add `zengchao0215/SensusCarPlay-Store@dev` in Homebrew to test. The package uses the same application ID as the upstream SensusCarPlay and replaces it. ApplicationVersion 1077 is deliberately above upstream's current version; normal upstream versions may not be offered as updates afterwards. See the source branch's VEHICLE-BUILD.md for version history and release instructions.

The first dev build is based on upstream 1.0.21-beta and has not yet been tested in a vehicle. 60/50 FPS are requested maxima, not measured frame rates. The 1.0.20 song and cover adaptation also needs vehicle validation.
