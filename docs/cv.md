# CV generator

Run these commands from the repository root. This repository maintains six RenderCV profiles from one master. Generated CVs and personal portraits remain local and are not published here.

- Edit `cv/master/jesus_erro_cv_master.yaml` and run `./render.sh` to build all six variants.
- To use one portrait across all variants, place a PNG at `images/jesus_erro_current.png` in your local checkout. Git ignores this path. When it is absent, the generator checks the legacy 2019 portrait for each variant before falling back to `CV_PHOTO` or the default path.

See [SOPS, age and RenderCV manual](../MANUAL_SOPS_AGE_RENDERCV.md) for setup and [repository structure](../STRUCTURE.md) for details.
