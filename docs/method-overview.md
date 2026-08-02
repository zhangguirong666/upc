# Method Overview

The UPC pipeline represents a glyph skeleton as an ordered sequence of local path primitives. UPC-B augments every discrete path token with explicit spatial anchors. The reconstruction model predicts a skeleton mask from this structural representation.

The workflow consists of font provenance recording, family-level splitting, Unicode selection, glyph shaping and rendering, skeleton extraction and topology repair, graph and pathlet construction, training-only codebook fitting, UPC-B encoding, controlled model training, topology-aware evaluation, and two runtime protocols.
