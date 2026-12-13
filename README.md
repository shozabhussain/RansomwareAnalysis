# REPROD: reproducible ransomware analysis

Code for the paper **[Towards Reproducible Ransomware Analysis](https://doi.org/10.1145/3607505.3607510)**, published at the ACM Cyber Security Experimentation and Test Workshop (CSET '23), Marina del Rey, CA, August 2023. A [free copy of the paper](https://www.csl.sri.com/users/gehani/papers/CSET-2023.Ransomware.pdf) is hosted by SRI.

Few open datasets show how real ransomware behaves when it runs. This pipeline builds one. It downloads every ransomware-tagged Windows binary from [MalwareBazaar](https://bazaar.abuse.ch/), runs each one in a fresh, isolated Windows 10 virtual machine while [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) records its activity, and turns each log into a data provenance graph with [SPADE](https://github.com/ashish-gehani/SPADE). The resulting dataset of activity logs and provenance graphs is published on [Zenodo](https://doi.org/10.5281/zenodo.7933806).

My role: first author. I designed the study, wrote this automation, ran the experiments, built the dataset, analysed the results and wrote the paper, working with researchers at LUMS and SRI International.

## Results

From the paper (Section 6.5 and 7):

| | runs |
|---|---:|
| Ransomware binaries executed (all Windows ransomware in MalwareBazaar) | 1,298 |
| Complete 10-minute ProcMon log, provenance graph inferred | **861** |
| Ransomware triggered but log disrupted (usually the ransomware encrypted the log) | 316 |
| ProcMon failed to terminate cleanly, unusable log | 72 |
| Log inaccessible and no visible ransomware effect | 49 |

Across the 861 usable runs, 279 changed the entropy ("density") of sentinel files in a honeypot folder and 224 changed the screen (screen lockers). The provenance graphs range from 24 to 349,064 vertices (median 1,042) and from 54 to 7.8 million edges (median 23,125).

## How it works

```
MalwareBazaar ──sha256 list──► vmAutomation.py (Windows host, VirtualBox)
                                  │ restore clean snapshot of ransomwareVm (Windows 10)
                                  │ download sample, start ProcMon, record sentinel-file density
                                  │ run sample for 10 minutes, take before/after screenshots
                                  │ collect PML log and densities, convert PML → XML
                                  ▼
                               spadeVm (Ubuntu 18.04, SPADE + PostgreSQL)
                                  │ getFileOperations.py / get_fileops.sh
                                  │ ProcMon XML → provenance graph → .dot (2 levels of ancestry)
                                  ▼
                               csv_populate.py → summary.csv (density change, new files, file ops)
```

| file | what it does |
|---|---|
| `setup.py` | creates the working folders and imports both VM images into VirtualBox with a clean snapshot |
| `configuration.py` | VM names, paths, timeouts and run count; reads the MalwareBazaar key from the environment |
| `vmAutomation.py` | the main loop: one sandboxed run per hash, with retries and timeouts |
| `getFileOperations.py`, `get_fileops.sh` | run inside spadeVm: feed the XML log to SPADE, export the graph and count file operations |
| `csv_populate.py` | summarises density changes, new files and file operations per sample into `summary.csv` |
| `SHA256 Collection/hashesSort.py` | queries MalwareBazaar metadata, keeps ransomware-tagged samples and sorts them by file type |

## Safety

This code downloads and executes **live ransomware**. Run it only on an isolated lab host, inside the provided virtual machines, with no shared drives or network access you care about. Never run the samples on your own machine.

## Running it

Requirements: a Windows host with VirtualBox 7, Python 3 and `tqdm`, plus the two VM images `ransomwareVm.ova` (Windows 10 prepared with ProcMon) and `spadeVm.ova` (Ubuntu 18.04 with SPADE). The images are available from the authors on request.

| VM | RAM | CPU | disk |
|---|---|---|---|
| ransomwareVm | 8 GB | 1 core | 68 GB |
| spadeVm | 32 GB | 2 cores | 50 GB |

1. Download and unzip [7-Zip](https://www.7-zip.org/) and [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) into the repository folder.
2. Put both `.ova` files in the repository folder and run `python setup.py`. It imports the images and takes their snapshots.
3. Set your MalwareBazaar API key: `set MALWAREBAZAAR_API_KEY=<your key>`.
4. Put the SHA256 hashes to run in `vm_hashes_exe.txt`, one per line. The supplied file lists the samples used in the paper. To refresh it, download `full_sha256.txt` from the [MalwareBazaar export page](https://bazaar.abuse.ch/export/) and run `SHA256 Collection/hashesSort.py`.
5. Run `python vmAutomation.py`. For each hash it collects the ProcMon log, file densities and screenshots, and calls spadeVm to build the provenance graph.
6. Run `python csv_populate.py` to write the per-sample summary to `summary.csv`.

To change a VM's settings, make the change, delete its snapshot, and take a new snapshot with the same name.

## Citation

```bibtex
@inproceedings{hussain2023reproducible,
  title     = {Towards Reproducible Ransomware Analysis},
  author    = {Hussain, Shozab and Waseem, Musa and Neeshat, Turyal and Batool, Rja and
               Ahmed, Omer and Zaffar, Fareed and Gehani, Ashish and Poggio, Andy and Yadav, Maneesh},
  booktitle = {Proceedings of the Cyber Security Experimentation and Test Workshop (CSET '23)},
  year      = {2023},
  publisher = {ACM},
  doi       = {10.1145/3607505.3607510}
}
```
