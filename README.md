# PhishLens datasets

Full dataset mirror for offline training. This repository is separate from the PhishLens application and must not be connected to Vercel.

Source: [ealvaradob/phishing-dataset](https://huggingface.co/datasets/ealvaradob/phishing-dataset). The upstream dataset card declares Apache-2.0; see `UPSTREAM_README.md` for original attribution and constituent data sources. Dataset authorship remains with the original contributors.

## Download

Install Git LFS, then clone and fetch the full files:

```bash
brew install git-lfs
git lfs install
git clone https://github.com/vijaihariharan31/phishlens-datasets.git
cd phishlens-datasets
git lfs pull
```

Files are stored through Git LFS, not as ordinary Git blobs. GitHub LFS storage and transfer quotas apply. A clone without LFS contains pointers instead of the full data.

| File | Contents |
| --- | --- |
| urls.json | URL classification samples |
| webs.json | Website HTML samples |
| texts.json | Email and SMS samples |
| combined_full.json | Combined source types |
| combined_reduced.json | Combined data with fewer URL samples |

Each record contains `text` and `label`: `0` means benign and `1` means phishing. Use `urls.json` for the URL model. Do not open suspicious dataset URLs directly.

To train the application, copy `urls.json` into the application checkout and follow its README. Raw dataset files are excluded from the application deployment.
