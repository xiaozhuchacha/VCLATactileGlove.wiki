# Terminology

Each segmented example (a .txt) is a 'sentence' and each component in a sentence is a 'word'. We then learn a grammar of valid sequences of words from our examples.

# Preliminaries

Need segmented examples (sentences) of a task, such as the following:

```
--- Segmentation time: 16-02-2017 09:02:40 ---
start,1481321992,989450972
move,1481321996,294858983
grasp_right,1481321996,634446845
twist,1481322000,186323076
ungrasp_right,1481322000,398085846
move,1481322001,876728565
grasp_right,1481322002,165052066
twist,1481322004,536896134
pull,1481322006,424933218

```

Next, create an `annotation_mapping.txt` which maps each annotation to an integer

```
move,1
grasp_left,2
grasp_right,3
ungrasp_left,4
ungrasp_right,5
twist,6
push,7
neutral,8
pull,9
```




# Procedure

1. Segment the examples
2. Place the all segmented examples into a folder. 
3. Run `pipeline.sh /path/to/setence_dir /path/to/annotation_mapping.txt`

### Manual Method

3. Run `python grammar_induction/annotation_to_sentence.py /path/to/sentences /path/to/annotation_mapping.txt` to produce integer-based sentences

   * This will produce `/path/to/sentences/sentences.txt`

4. Run `grammar_induction/grammar_viz/SentencesToGrammar.sh /path/to/sentences/sentences.txt /path/to/sentences/grammar.txt` to produce the grammar from the sentences

   * This will produce `/path/to/sentences/grammar.txt`
   * NOTE: all indices in `annotation_mapping.txt` will be decremented by 1 for this step

5. Run `python grammar_induction/grammar_viz/grammar_viz.py path/to/grammar.txt path/to/output.dot path/to/annotation_mapping.txt` to produce a `.dot` of the grammar

   * This will produce `grammar_induction/grammar_viz/grammar.dot`
   * NOTE: all indices in `annotation_mapping.txt` will be decremented by 1 for this step

6. Run `dot grammar_induction/grammar_viz/grammar.dot -Tpng > grammar_induction/grammar_viz/grammar.png`

   * NOTE: there is no way to guarantee the ordering when the `.png` is produced. The grammar itself contains the correct ordering of AND nodes, but the visualization probably shows otherwise.
   * NOTE: all indices in `annotation_mapping.txt` will be decremented by 1 for this step

### Sampling parse graph
The code was run with IntellijIdea IDE, using JDK 1.8.

1. Put the generated `grammar.txt` under the directory of `grammar_induction` (jAOG).

2. Go to `jAOG` under `grammar_induction` directory and open the source code of class Sampler (Sampler.java).

3. In Sampler.java, line 23, `int nSamples` is the times of sampling. Line 24, the parameter of class `Grammar`'s constructor is the `grammar.txt` that we generated before. Line 28, the parameter of `c.saveToFile` is the output file of the code.

4. Go to configuration view, change `Main class` into `aog.sample.Sampler`. Choose working directory as `jAOG`.

5. Build the source code, and run.