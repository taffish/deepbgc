deepbgc 0.1.31-r1

Purpose:
  TAFFISH wrapper for DeepBGC 0.1.31, a deep-learning tool for
  biosynthetic gene cluster detection and classification.

Usage:
  taf-deepbgc [DEEPBGC_ARGS...]
  taf-deepbgc -- [DEEPBGC_ARGS...]
  taf-deepbgc deepbgc pipeline --help

Wrapper options:
  -h, --help       Show this TAFFISH help.
  -v, --version    Show the TAFFISH package version.
  --compile        Print generated shell code instead of running it.
  --               Pass following option-leading arguments to the default
                   upstream command, deepbgc.

Default upstream command:
  deepbgc

Main upstream subcommands:
  download    Download trained models and Pfam data.
  info        Show downloaded model and data status.
  prepare     Annotate proteins and Pfam domains.
  pipeline    Run preparation, detection, classification, and report writing.
  train       Train custom detector or classifier models.

Examples:
  taf-deepbgc -- --help
  taf-deepbgc deepbgc pipeline --help
  taf-deepbgc deepbgc download
  taf-deepbgc deepbgc info

Production data:
  DeepBGC production runs require external models and Pfam data. The container
  includes DeepBGC, HMMER, Prodigal, TensorFlow, Keras, hmmlearn, and Python
  libraries, but it does not bundle the production DeepBGC models or Pfam-A
  database.

  Use upstream download explicitly with a user-managed directory:
    DEEPBGC_DOWNLOADS_DIR=/path/to/deepbgc-data taf-deepbgc deepbgc download

  For reproducible runs, keep downloads there and set:
    DEEPBGC_DOWNLOADS_DIR=/path/to/deepbgc-data

  The wrapper forwards DEEPBGC_DOWNLOADS_DIR and
  DEEPBGC_DATA_RELEASE_VERSION into Docker, Podman, and Apptainer runs. Use a
  path visible inside the container, such as a directory under the current
  project.

  The official PyPI deepbgc[hmm] extra dependency hmmlearn is bundled, so HMM
  and ClusterFinder model classes can be imported when users provide the
  corresponding upstream model files or training configs.

Typical pipeline:
  DEEPBGC_DOWNLOADS_DIR=/path/to/deepbgc-data \
  taf-deepbgc deepbgc pipeline --prodigal-meta-mode --output sample.deepbgc sample.fna

Protein input:
  DEEPBGC_DOWNLOADS_DIR=/path/to/deepbgc-data \
  taf-deepbgc deepbgc pipeline --protein --output proteins.deepbgc proteins.fa

Command mode:
  This app keeps TAFFISH command mode enabled. DeepBGC subcommands such as
  pipeline, prepare, download, info, and train should be called through the
  upstream executable name:
    taf-deepbgc deepbgc pipeline --help

Inputs:
  DeepBGC accepts nucleotide FASTA or GenBank input for pipeline and prepare.
  Protein input is available with --protein. Upstream extension detection
  accepts .fa, .fna, .fasta, .gbk, .gb, .genbank, and .gbff. In --protein mode,
  use a FASTA extension such as .fa or .fasta; .faa is not accepted upstream.

Outputs:
  The pipeline writes an output directory with LOG.txt, full GenBank output,
  BGC GenBank and TSV files, Pfam TSV files, antiSMASH JSON, evaluation plots
  when enabled, and README.txt.

Platform:
  Native platform is linux/amd64. Docker and Podman runs on arm64 hosts use
  linux/amd64 emulation via wrapper runtime args. Apptainer users should run
  this image on an amd64-capable environment.

Boundaries:
  This app exposes upstream DeepBGC. It does not bundle production models or
  Pfam-A data, does not replace antiSMASH, does not assemble genomes, does not
  perform manual natural-product curation, and does not provide a full BGC
  workflow. Network access is only expected for user-invoked commands such as
  deepbgc download.

Validation:
  Smoke tests check DeepBGC version/help, Python imports including hmmlearn and
  DeepBGC HMM classes, a tiny in-memory HMM construction/prediction path, HMMER
  and Prodigal helper versions, an offline tiny HMMER/Pfam pipeline path, and
  the explicit missing-Pfam failure message. They do not download or validate
  production DeepBGC models or the full Pfam database.
