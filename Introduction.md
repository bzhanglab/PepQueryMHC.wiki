Rapid Prioritization of Tumor Antigens from Immunopeptides


# Arguments

| Long     | Short | Value               | Description                                         | Default | Mandatory |
| :------- | :---- | :------------------ | :-------------------------------------------------- | :------ | :-------- |
| input    |  i    | string (.tsv)       | input file path                                     | NA      |     Y     |
| bam      |  b    | string (.bam)       | bam file path                                       | NA      |     Y     |
| output   |  o    | string              | output file path                                    | NA      |     Y     |
| mode     |  m    | scan, target        | mode of match                                       | target  |     N     |
| sequence |  s    | peptide, nucleotide | sequence type                                       | peptide |     N     |
| count    |  c    | primary, all        | type of countable reads                             | primary |     N     |
| equal    |  e    | NA                  | I is equivalent to L (only available for scan mode) | NA      |     N     |
| thread   |  @    | integer             | the number of threads                               | 4       |     N     |

## Mode

* Scan mode: It counts all reads matching the given sequences by traversing all reads and annotates their genomic information
* Target mode: It counts all reads matching the given 3-tuple <Sequence, Location, Strand>. Target mode requires .bai in advance.


