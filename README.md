# PLC Project Viewer

[Open PLC Project Viewer](https://plcprojectviewer.com/) · [Browse issues](https://github.com/jfk-solutions/PlcProjectViewer/issues) · [Get help or give feedback](https://github.com/jfk-solutions/PlcProjectViewer/issues/new/choose)

PLC Project Viewer (formerly TIA QuickView) lets you review PLC logic, HMI screens and electrical schematics in your browser. You can trace a signal across blocks, compare two versions of a project or check an EPLAN drawing alongside the PLC program.

JFK Solutions maintains this public repository for questions, bug reports and feature requests. The application source code is private.

## Open your first project

1. [Launch the viewer](https://plcprojectviewer.com/) and drop a project file or archive into the window. For projects with multiple files, select the project folder or zip the entire folder so the viewer can find related files.
2. Expand the project tree and open a block, screen or drawing. In a supported diagram, double-click a block call to open the referenced block.
3. To review changes, open a second version. Right-click the first project or block and choose **Select for comparison**, then right-click its counterpart and choose **Compare with**.

## Example formats

| Engineering system | Files you can try |
| --- | --- |
| Siemens TIA Portal and STEP 7 Classic | `.ap*`, `.zap*`, `.s7p` |
| Beckhoff TwinCAT | `.tnzip`, `.tszip`, `.plcproj` |
| CODESYS | `.project`, `.projectarchive` |
| Rockwell Studio 5000 and FactoryTalk View | `.acd`, `.l5x`, `.l5k`, `.apa`, `.mer` |
| Schneider Control Expert | `.stu`, `.sta` |
| EPLAN | `.zw1`, `.z13` |

Available views depend on the file format, engineering software version and data saved in the project.

## Get help or share feedback

[Search existing issues](https://github.com/jfk-solutions/PlcProjectViewer/issues?q=is%3Aissue) first. If you find a match, add any new details there.

- [Report a bug](https://github.com/jfk-solutions/PlcProjectViewer/issues/new?template=bug.yml) if a file fails to open or something looks wrong.
- [Request a feature](https://github.com/jfk-solutions/PlcProjectViewer/issues/new?template=feature.yml) to suggest a workflow or file format.
- [Ask a question](https://github.com/jfk-solutions/PlcProjectViewer/issues/new?template=question.yml) if you need help using the viewer.

**Issues and attachments are public.** Use fictional examples. Keep customer projects, proprietary logic, credentials, licence keys and plant network details private. Check screenshots and error messages for sensitive information before posting.
