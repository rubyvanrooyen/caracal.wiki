The biggest difference between CASA and CARACal is that CASA provides an IPython interface through which commands are executed directly, while CARACal requires a config describing the anticipated pipeline processing workflow and this config is used to invoke the data processing.

In practice CASA commands are summarised in a python script and the script is executed ("run") as a "pipeline" for standard processing of the data.
Which is the concept implemented by CARACal config files, with the CARACal config file containing the sequence of processing commands (called "workers") that defines the desired parameters per command.
Thus, a config file describes the full processing recipe with each worker running in sequence to execute the command or set off commands assigned to that worker.

CARACal executes the CASA commands but instead of having to declare the entire command each time, CARACal’s Stimela pipeline software uses the config parameters to construct and run the full CASA command.
Because of Stimela's dockerised container approach, it is also easier to update and re-run selected workers from the config.

This memo summarises the relation between CASA processing commands and CARACal config workers as guidelines to construct processing pipelines for both wide band and narrowband data.
The reader is referred to the recommended CARACal workflows that can be found as part of the Caracal documentation, with the suggested workflows forming part of the data reduction discussions.

The command definition is listed in tabular structure to show the mapping of CASA commands to Caracal pipeline workers.
The CARACal column (left) shows examples of the CARACal "worker" definitions to achieve to corresponding CASA command (on the right).


## Flagging and calibration
The general steps for calibration:
* "Transformation" of data by extracting calibrator targets in a separate measurement set
* "Prepping" the split calibrator data set such as `fixvis` and `clearcal` functions
* Flagging the data    
This step can be a set of Stimela workers or a single worker grouping associated or all flagging tasks.
Typically include standard shadowing and known RFI channel flagging, removing per antenna auto-correlations, as well as additional bad data channels and time ranges identified for flagging by manual inspection of calibrator data.
* Finally antenna based or cross calibration

<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td colspan="2">Extract observed data</td>
</tr>

<tr>
<td>
<pre>
general:
  prefix: pipelinename
  msdir: msdir
  rawdatadir: ms-orig
  output: output-dir-name
</pre>
</tr>

<tr>
<td>
<pre>
getdata:
  dataid: [msfilename]
  extension: ms
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
msfile='msfilename.ms'
</pre>
</tr>

<tr>
<td>
<pre>
obsconf:
  refant: auto
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
refant=''
</pre>
</tr>

<tr>
<td>
<pre>
transform__calibrators:
  enable: true
  label_out: cal
  field: calibrators
  split_field:
    enable: true
    col: data
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
cal_msfile='msfilename-cal.ms'
split(vis=msfile, outputvis=cal_msfile, field='0,2', datacolumn='data')
</pre>
</tr>

<tr>
<td>
<pre>
prep__calibrators:
  enable: true
  label_in: cal
  field: calibrators
  fixuvw:
    enable: true
  clearcal: true
  specweights:
    enable: true
    mode: uniform
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
fixvis(vis=cal_msfile)
clearcal(cal_msfile)
</pre>
</tr>

<tr>
<td>
<pre>
# apply transform using caracal
caracal -sw transform__calibrators -ew prep__calibrators -c run-caracal-config.yml
# caracal cal data MS: msfilename-cal.ms
</pre>
</tr>

</table>




<table>
<tr>
<td>CARACal</td>
<td>CASA</td>
</tr>

<tr>
<td colspan="2">Flagging calibrator data</td>
</tr>

<tr>
<td>
<pre>
flag__calibrators:
  enable: true
  label_in: cal
  field: calibrators
  flag_autocorr:
    enable: true
  flag_shadow:
    enable: true
  flag_spw:
    enable: true
    # flagging out RFI channels from TM
    chans: '*:856~940MHz, *:1180~1300MHz,*:1658~1800MHz,*:1420.0~1421.3MHz'
    ensure_valid: false
  flag_mask:
    enable: true
    mask: meerkat.rfimask.npy
    uvrange: '0~1000'
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=cal_msfile, mode='manual', antenna='*&&&', action='apply')
flagdata(vis=cal_msfile, mode='shadow')
flagdata(vis=cal_msfile, mode='manual', spw='*:856~940MHz, *:1180~1300MHz,*:1658~1800MHz,*:1420.0~1421.3MHz', action='apply')
</pre>
</tr>

<tr>
<td>
<pre>
flag__cal_rfi:
  enable: true
  label_in: cal
  field: calibrators
  flag_rfi:
    enable: true
    flagger: tricolour
    tricolour:
      strategy: khruschev.yaml
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
# GPS
flagdata(vis=msfile, mode='manual', spw='*:1565MHZ~1585MHZ;1217MHZ~1237MHZ;1375MHZ~1387MHZ;1166MHZ~1186MHZ', flagbackup=False)
# GLONASS
flagdata(vis=msfile, mode='manual', spw='*:1592MHZ~1610MHZ;1242MHZ~1249MHZ, flagbackup=False)
# Galileo
flagdata(vis=msfile, mode='manual', spw='*:1191MHZ~1217MHZ;1260MHZ~1300MHZ, flagbackup=False)
# Afristar
flagdata(vis=msfile, mode='manual', spw='*:1453MHZ~1490MHZ', flagbackup=False)
# IRIDIUM
flagdata(vis=msfile, mode='manual', spw='*:1616MHZ~1626MHZ', flagbackup=False)
# Inmarsat
flagdata(vis=msfile, mode='manual', spw='*:1526MHZ~1554MHZ', flagbackup=False)
</pre>
</tr>

<tr>
<td>
<pre>
flag__cal_manual:
  enable: true
  label_in: cal
  field: calibrators
  flag_spw:
    enable: true
    chans: '*:1166MHz~1186MHz,*:1217MHz~1237MHz,*:1375MHz~1387MHz,*:1565MHz~1585MHz'
    ensure_valid: false
  flag_time:
    enable: true
    timerange: '2021/07/05/16:17:30~2021/07/05/16:18:51'
    ensure_valid: false
  flag_antennas:
    enable: true
    antennas: 'm054'
    ensure_valid: false
</pre>
<td style="text-align: center; vertical-align: middle;">
<pre>
flagdata(vis=cal_msfile, mode='manual', spw='*:1166MHz~1186MHz,*:1217MHz~1237MHz,*:1375MHz~1387MHz,*:1565MHz~1585MHz', action='apply')
flagdata(vis=cal_msfile, mode='manual', timerange='16:17:30~16:18:51', action='apply')
flagdata(vis=cal_msfile, mode='manual', antenna='m054', action='apply')
</pre>
</tr>

<tr>
<td>
<pre>
# flag calibrator dataset
caracal -sw flag__calibrators -ew flag__cal_manual -c run-caracal-config.yml
</pre>
</tr>

</table>




## Data Inspection

## Imaging

## Spectral line analysis