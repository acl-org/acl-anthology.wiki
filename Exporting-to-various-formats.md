# Exporting
We allow for the papers and volumes of the anthology be exported to various format for both referencing and importing into different digital libraries. All export functions are under the export namesapce and are called like this: `rake export:function['arguments']`. All output files are found in the export folder.
## ACM
The export is according to [this instructions](http://www.acm.org/publications/icps-instructions/). The output will be one csv file and one zip containing all the papers for EACH volume. Output folder is `acm`.

To export the csv file for volume D12-1:
```
$ rake export:acm_volume_csv['D12-1']
```
To zip all the papers in a pdf file:
```
$ rake export:acm_volume_zip['D12-1']
```
To export the csv files for all volumes:
```
$ rake export:acm_full['csv']
```
To zip all the papers for all volumes(!!!Takes a lot of time):
```
$ rake export:acm_full['zip']
```
To export the full anthology as acm (!!!Takes a lot of time++):
```
$ rake export:acm_full
```