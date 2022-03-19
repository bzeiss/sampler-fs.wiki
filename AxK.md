# AxK FS

Supposedly the fs is based on sysex blobs + wav files with a custom naming scheme.

## Test Images

* a4k-test-01.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * Number of Partitions: 1
  * PartitionName: "New Partition   "

* a4k-test-02.hds
  * size: 1048576 bytes
  * FormatType: Physical
  * Number of Partitions: 1
  * PartitionName: "New Partition   "
  * Program: none
  * Sample: none
  * Sequence: none

* a4k-test-03.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * PartitionName: "New Partition   "
  * Program: none
  * Sample: none
  * Sequence: none
  * Volumes:
    * "New Volume"

* a4k-test-04.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * PartitionName: "New Partition   "
  * Program: none
  * Sample: none
  * Sequence: none
  * Volumes:
    * "New Volume 1"
    * "New Volume 2"

* a4k-test-05.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * PartitionName: "New Partition   "
  * Program: none
  * Sample:
    * "New SmpBank"
  * Sequence: none
  * Volumes:
    * "New Volume"

* a4k-test-06.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * PartitionName: "New Partition   "
  * Program:
    * 001: "Pgm 001"
  * Sample: none
  * Sequence: none
  * Volumes:
    * "New Volume"

* a4k-test-07.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * PartitionName: "New Partition   "
  * Program:
    * 001: "Pgm 001"
    * 002: "Pgm 003"
  * Sample: none
  * Sequence: none
  * Volumes:
    * "New Volume"

* a4k-test-08.hds
  * size: 1048576 bytes
  * FormatType: Logical
  * PartitionName: "New Partition   "
  * Program: none
  * Sample:
    * "SINE"
      * SINE.WAV - 80328 bytes - PCM - Little/Signed - Bit rate: constant - 1 Channel - 44.1 Khz - 16 Bit - Mono
  * Sequence: none
  * Volumes:
    * "New Volume"

## Documentation

* [A3000 Documentation](https://usa.yamaha.com/files/download/other_assets/3/328693/A3000E.PDF): midi data format on pages 352-362
* [A4000 Documentation](https://de.yamaha.com/files/download/other_assets/1/328621/A5000E.PDF): midi data format on pages 274-286