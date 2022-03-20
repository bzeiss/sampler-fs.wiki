# AxK FS

Supposedly the fs is based on sysex blobs + wav files with a custom naming scheme.

## Test Images

| Name            | Size          | FormatType | No. of partitions | PartitionName                 | Program                                                     | Sample                     | Sequence | Volumes                                                     |
|-----------------|---------------|------------|-------------------|-------------------------------|-------------------------------------------------------------|----------------------------|----------|-------------------------------------------------------------|
| a4k-test-01.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> |                                                             |                            |          |                                                             |
| a4k-test-02.hds | 1048576 bytes | Physical   | 1                 | <pre>"New Partition   "</pre> |                                                             |                            |          |                                                             |
| a4k-test-03.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> |                                                             |                            |          | <pre>- "New Volume"</pre>                                   |
| a4k-test-04.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> |                                                             |                            |          | <pre>- "New Volume 1"</pre><br/><pre>- "New Volume 2"</pre> |
| a4k-test-05.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> |                                                             | <pre>- "New SmpBank"</pre> |          | <pre>- "New Volume"</pre>                                   |
| a4k-test-06.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> | <pre>- 001: "Pgm 001"</pre>                                 |                            |          | <pre>- "New Volume"</pre>                                   |
| a4k-test-07.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> | <pre>- 001: "Pgm 001"</pre><br/><pre>- 002: "Pgm 003"</pre> |                            |          | <pre>- "New Volume"</pre>                                   |
| a4k-test-08.hds | 1048576 bytes | Logical    | 1                 | <pre>"New Partition   "</pre> |                                                             | <pre>- "SINE"</pre>        |          | <pre>- "New Volume"</pre>                                   |

### Embedded Wave Files

* "SINE": SINE.WAV - 80328 bytes - PCM - Little/Signed - Bit rate: constant - 1 Channel - 44.1 Khz - 16 Bit - Mono

## Documentation

* [A3000 Documentation](https://usa.yamaha.com/files/download/other_assets/3/328693/A3000E.PDF): midi data format on pages 352-362
* [A4000 Documentation](https://de.yamaha.com/files/download/other_assets/1/328621/A5000E.PDF): midi data format on pages 274-286