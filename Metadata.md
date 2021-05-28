You can specify Metadata that goes into the PDF properties. The following fields are supported:

|Field|Notes|
------|-----
Title|PDF Title
Subject|PDF Subject
Keywords|PDF Keywords
Author|PDF Author

PDF title is picked up from two places, in decreasing order of priority:

1. Title in markdown metadata.
2. The text of the first H1 in the markdown.

The PDF Creator and Producer are set to `pystitcher/__version__` where __version__ is the pystitcher version.