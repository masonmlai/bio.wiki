Three interfaces--`Sequence`, `Annotation`, and `Alignment`--form the core of this library, and they define the behavior of the majority of the "data" classes.

### Sequences

A `Sequence` is defined as a name coupled with a string of nucleotides. The simplest is a FASTA record, which is represented as a `FastaSequence`. The `FastqSequence` is a representation of a FASTQ record, and conceptually is just a `FastaSequence` with a Phred-quality-score field.

### Annotations

An `Annotation` is a genomic region or interval. The simplest `Annotation` is a `Block`, which is a contiguous genomic interval. Several `Block`s can form a `BlockedAnnotation`, which can form the basis of, for example, genes with multiple exons. Th

### Alignments

An `Alignment` is simply a pairing of a `Sequence` with an `Annotation`--a string of base pairs and where they are found within a genome.

### Reading files

Files are read by the corresponding `FileParser`. For example, BED files are read by a `BedParser`. You can use FileParsers in several ways:

as an iterator,

    try (FastqParser fs = new FastqParser(Paths.get("/path/to/file.fastq")) {
        while (fs.hasNext()) {
            FastqSequence f = fs.next();
            doSomething(f);
        }
    }

as a stream,

    long numPositives = (new BedParser(Paths.get("/path/to/file.bed")))
        .stream()
        .filter(b -> b.getStrand().equals(Strand.POSITIVE))
        .count();

and as a list.

    List<FastaSequence> fs = (new FastaSequence(Paths.get("/path/to/file.fa"))).toList();

When reading in a file as a list, be aware that there is no check to see if you have enough memory to hold the entire file.