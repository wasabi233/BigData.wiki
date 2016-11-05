### Import data to the graph database
- Use the command line interface. Interactive console: g-shell. bash like grammar.
- Use the visualizer.

## G-shell
### Start gShell
```
./gShell interactive
```
To exit, type `close_all` or `Ctrl-c`.
### Batch Mode
```
./gShell interactive < <batch_file> (e.g., ./gShell interactive < script.txt)
```
The batch mode is a variant of the interactive mode, where the commands stored in a text file `<batch_file>` are redirected to the interactive mode (using <) and executed sequentially.
> Note that close_all needs to be included as the last command in the file in order to exit from gShell.

### Input & Output

