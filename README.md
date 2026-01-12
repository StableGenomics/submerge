
Submerge is an exploratory tool to make pangenome visualization quick and accessible for all.  It's essentially a wrapper of `odgi` commands, to efficiently extract pangenome subgraphs and generate subgraph statistics and visuals. 

## Installation

Pull the container from Docker Hub:
```bash
export SINGULARITY_TMPDIR=/scratch/tmp
singularity pull docker://jonahcullen/submerge:latest
```
This creates a file called `submerge_latest.sif` in your current directory.

*Note*: Many HPC clusters don't allow Docker due to security requirements but support Singularity/Apptainer instead. When pulling the Docker image, set `SINGULARITY_TMPDIR` to a location with sufficient space (like `/scratch` or `/local`) since the conversion process requires substantial temporary storage that may exceed default `/tmp` limits.
## Quick Test

Check that it works:
```bash
singularity run submerge_latest.sif --help
```
You should see the submarine ASCII art and usage information.
## Usage

Basic command structure:
```bash
singularity run submerge_latest.sif \
  --input your_graph.og \
  --bed your_regions.bed \
  --gtf your_annotations.gtf \
  --threads 4
```
### Arguments
```
 Arguments:
   -i, --input      Path to input ODGI graph (.og)
   -b, --bed        BED file with regions to extract (simplified format)
   -g, --gtf        GTF file for annotations
   -p, --prefix     Chromosome prefix (default: 'RefT2Tv5_incY#0#')
   -o, --outdir     Base output directory (default: 'depths')
   -t, --threads    Number of threads (default: 1)
   -f, --force      Force rerun even if outputs exist
   -v, --verbose    Verbose output
   --help           Display this help message
```

### Example with Test Data
If you have the example files from the help documentation:
```bash
singularity run submerge_latest.sif \
  --input chr31.full.og \
  --bed regions.bed \
  --gtf GCF_041296265.1_TB-T2T_genomic.nice.gtf \
  --threads 4
```

## BED File Format

Create a simple BED file with your regions:
```bash
cat > regions.bed << 'EOF'
#Chr    Start       End         Directory    Region_ID          Graph_ID
chr31   11938000    11943000    Test         chr31_ExampleL1    epic-v0.4
EOF
```
Any hashed out (#) line in the BED file will be ignored.
## Output

Results will be saved in`./depths/{Directory}/{Region_ID}` directory by default:
- `depths/Test/chr31_ExampleL1/` - for the example above

Each region folder contains:
- `.sort.og` - Sorted Graph
- `.stats.yaml` - Graph Statistics
- `.VIZ.*.png` - 1D Visualizations
- `.gfa` - Graph file for Bandage
- `.annotation.csv` - Annotations

## Common Options

```bash
# Use more threads
singularity run submerge_latest.sif -i graph.og -b regions.bed -g annot.gtf -t 16

# Custom output directory
singularity run submerge_latest.sif -i graph.og -b regions.bed -g annot.gtf -o results

# Custom path prefix
singularity run submerge_latest.sif -i graph.og -b regions.bed -g annot.gtf -p 'RefT2Tv5_incY#0#'

# Force rerun (skip existing outputs check)
singularity run submerge_latest.sif -i graph.og -b regions.bed -g annot.gtf -f

# Verbose mode
singularity run submerge_latest.sif -i graph.og -b regions.bed -g annot.gtf -v
```

## That's It!

SUBMERGE automatically binds your current directory, so all your input files and outputs are accessible without extra configuration.


# Additional Information

## odgi Command Usage

Full odgi documentation can be found here: [Manual](https://odgi.readthedocs.io/en/latest/index.html). Using the `--verbose` argument will output the explicit use of these commands, as used by the Submerge workflow, in the `submerge.command.log` file.
- [odgi extract](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_extract.html): Extract subgraphs based on BED file coordinates
- [odgi sort](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_sort.html): Sorts .og graphs
- [odgi flip](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_flip.html): Reorient (flip) any reverse complement paths relative to the graph
- [odgi paths](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_paths.html): Identifies all paths in a graph
- [odgi stats](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_stats.html): Generates graph statistics
		*Note*: In addition to the stats generated from `odgi stats` the `.yaml` file also include the number of Included Haplotypes and Path Count to quickly identify if there are discrepancies, i.e. haplotypes not present or over represented in the region.  
- [odgi viz](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_viz.html): Generates 1D visualizations for graphs
- [odgi position](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_position.html): Liftover path coordinates (from the gtf) to graph coordinates
- [odgi view](https://odgi.readthedocs.io/en/latest/rst/commands/odgi_view.html): Convert .og files into .gfa files for bandage visualizations 

## Working with Files in Different Directories

### If Your Files Are Scattered
Singularity automatically binds your `$HOME` directory, so if your files are anywhere under your home directory, they'll be accessible using their full paths:
```bash
singularity run submerge_latest.sif \
  --input ~/data/graphs/chr2.full.og \
  --bed ~/projects/regions/Test.bed \
  --gtf ~/reference/annotations.gtf \
  --threads 4
```

### Files Outside $HOME (e.g., /scratch, /work, /data)
If your files are in directories like `/scratch`, `/work`, or other non-home locations, you need to bind them:
```bash
singularity run --bind /scratch:/scratch submerge_latest.sif \
  --input /scratch/project/chr2.full.og \
  --bed /scratch/project/Test.bed \
  --gtf /scratch/reference/annotations.gtf \
  --threads 4
```

**Multiple bind points:**
```bash
singularity run \
  --bind /scratch:/scratch \
  --bind /work:/work \
  --bind /data:/data \
  submerge_latest.sif \
  --input /scratch/graphs/file.og \
  --bed /work/regions.bed \
  --gtf /data/annotations.gtf
```

### Best Practice: Work from Your Data Directory
The simplest approach is to `cd` into your data directory first:
```bash
# Navigate to where your data is
cd /scratch/my-project

# Run from there (everything is in current directory)
singularity run ~/containers/submerge_latest.sif \
  --input chr2.full.og \
  --bed Test.bed \
  --gtf annotations.gtf \
  --threads 4
```

**Outputs will be created in your current directory** (`/scratch/my-project/depths/`).

### ⚠️ Don't Copy Large Files
**BAD IDEA:**
```bash
# Don't do this with large .og files!
cp /scratch/huge-data/chr2.full.og ~/
```
Large pangenome graphs can be many GB. Instead, use one of the approaches above to access files where they already exist.