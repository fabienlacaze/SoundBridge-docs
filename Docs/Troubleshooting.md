# Troubleshooting

| Symptom | What to check |
|---|---|
| No answer at all | The editor is closed, the plugin is disabled, or the request went to the `Saved` folder of another project. Search the Output Log for `LogSoundBridge`. |
| `sound_ack.json` appears, but no answer | The command is still running, or a dialog is waiting for you in the editor. |
| "Unknown command" | Check the spelling in the [API reference](Commands.md). |
| "Missing ..." | A required argument is absent. Its name is in the message. |
| "... not found" | Asset paths start with `/Game/` and have no file extension: `/Game/Folder/Asset`. |
| Malformed JSON | Write the file in UTF-8, and use `/` in Windows paths: `C:/Temp/file.json`. |
| The changes are lost after a restart | They were not saved. Call the save command of the plugin, or save in the editor. |
| The command is refused | See the [permissions](Protocol.md#permissions). |

## Questions

**Is it included in my packaged game?** No. It is an editor module.

**Does it open a network port?** No. It only reads and writes files in your project.

**Can several plugins of the same family work together?** Yes. Each one has its own folder in `Saved`, and none needs another one.

**macOS or Linux?** Not supported.

**Something else?** [Open an issue](https://github.com/fabienlacaze/SoundBridge-docs/issues), with the request, the answer and your version of Unreal.
