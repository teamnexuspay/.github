# NexusPay — cross-border payments in 60 seconds

NexusPay links domestic instant payment systems through one shared hub, based on the
BIS Innovation Hub's Project Nexus blueprint, with a Drunix (Hyperledger Fabric) ledger.
A payment is credited within 60 seconds, or cancelled automatically — never stuck.

**DRUNIX Hackathon 2026 · Team BNS Workflow · Prototype**

## Demo
- **Live demo (sender app):** http://k8s-default-sourceps-60f8647a33-f3ff9f7cf8a11031.elb.ap-southeast-2.amazonaws.com/
  Sign in with `test` / `test` for mock test. Contact team for live end to end demo.
- **Demo video:** [NexusPay — "Remittance Demo: Powered by NexusPay"](https://youtube.com/shorts/Di2mYvOuuVQ)

## Supporting material
- **Teaser video:** [NexusPay — "Sixty Seconds"](https://youtu.be/-LVdPU99M3g)
- **Digital poster:** [NexusPay poster](https://github.com/teamnexuspay/.github/blob/main/NexusPay-Poster.jpeg)
- **Brochure:** [NexusPay Platform Overview (PDF)](https://github.com/teamnexuspay/.github/blob/main/NexusPay-Brochure.pdf)

## Repositories
| Repository | Role |
|---|---|
| [nexuspay-platform](https://github.com/teamnexuspay/nexuspay-platform) | Shared hub code, Drunix chaincode, platform services |
| [source-gateway](https://github.com/teamnexuspay/source-gateway) | Hub entry for the source IPS and FX providers |
| [destination-gateway](https://github.com/teamnexuspay/destination-gateway) | Hub delivery to the destination IPS; 60-second timers |
| [source-psp](https://github.com/teamnexuspay/source-psp) | Sender's payment app (React UI + API) |
| [source-ips-operator](https://github.com/teamnexuspay/source-ips-operator) | Source instant payment system |
| [source-sap](https://github.com/teamnexuspay/source-sap) | Source settlement access provider |
| [fxp](https://github.com/teamnexuspay/fxp) | FX provider: rates, quotes, payment notifications |
| [destination-ips-operator](https://github.com/teamnexuspay/destination-ips-operator) | Destination instant payment system |
| [destination-sap](https://github.com/teamnexuspay/destination-sap) | Destination settlement access provider: holds the FX providers' accounts and pays out |
| [destination-psp](https://github.com/teamnexuspay/destination-psp) | Recipient's bank: checks the account and credits the recipient |

Contact: [teamnexuspay@gmail.com](mailto:teamnexuspay@gmail.com)
