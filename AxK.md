# AxK FS

Supposedly the fs is based on sysex blobs + wav files with a custom naming scheme.

## Test Images

| Name            | Size          | FormatType | No. of partitions | PartitionName            | Program                                     | Sample                | Sequence | Volumes                                           |
|-----------------|---------------|------------|-------------------|--------------------------|---------------------------------------------|-----------------------|----------|---------------------------------------------------|
| a4k-test-01.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " |                                             |                       |          |                                                   |
| a4k-test-02.hds | 1048576 bytes | Physical   | 1                 | <nobr>"New Partition   " |                                             |                       |          |                                                   |
| a4k-test-03.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " |                                             |                       |          | <nobr>- "New Volume"                              |
| a4k-test-04.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " |                                             |                       |          | <nobr>- "New Volume 1"<br/><nobr>- "New Volume 2" |
| a4k-test-05.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " |                                             | <nobr>- "New SmpBank" |          | <nobr>- "New Volume"                              |
| a4k-test-06.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " | <nobr>- 001: "Pgm 001"                      |                       |          | <nobr>- "New Volume"                              |
| a4k-test-07.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " | <nobr>- 001: "Pgm 001"<br/>- 002: "Pgm 003" |                       |          | <nobr>- "New Volume"                              |
| a4k-test-08.hds | 1048576 bytes | Logical    | 1                 | <nobr>"New Partition   " |                                             | <nobr>- "SINE"        |          | <nobr>- "New Volume"                              |

### Embedded Wave Files

* SINE.WAV - 80328 bytes - PCM - Little/Signed - Bit rate: constant - 1 Channel - 44.1 Khz - 16 Bit - Mono

## Documentation

* [A3000 Documentation](https://usa.yamaha.com/files/download/other_assets/3/328693/A3000E.PDF): midi data format on pages 352-362
* [A4000 Documentation](https://de.yamaha.com/files/download/other_assets/1/328621/A5000E.PDF): midi data format on pages 274-286