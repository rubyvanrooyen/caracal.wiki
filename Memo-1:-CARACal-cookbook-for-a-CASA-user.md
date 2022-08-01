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
    <thead>
        <tr>
            <th>CARACal</th>
            <th>CASA</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colpan=2>Extract observed data</td>
        </tr>
    </tbody>
</table>

## Data Inspection

## Imaging

## Spectral line analysis