Extending the functionality of GIANI and/or modifying the underlying pipeline is relatively straightforward for Java developers. Below is a simple example illustrating how GIANI might be modified to integrate an alternative algorithm for nuclear segmentation. You can get more information on the API [here](https://djpbarry.github.io/Giani_Javadocs/).

### Project Setup

The easiest way to incoporate GIANI into your Java project is to use [Maven](https://maven.apache.org/index.html) - just add the following to your pom.xml file:

```xml
    <repositories>
        <repository>
            <id>github</id>
            <url>https://maven.pkg.github.com/djpbarry/*</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>net.calm</groupId>
            <artifactId>giani</artifactId>
            <version>3.1.3</version>
        </dependency>
    </dependencies>
```
The GIANI package is hosted on GitHub Packages, which presents one minor complication: in order for the above to work, a GitHub account is needed, along with the necessary authentication - [read the GitHub Docs for more information](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry#authenticating-to-github-packages).

Once your Java project is correctly configured, the necessary code can be written. This is a three step process:
1. Write the code defining the process for performing nuclear segmentation
2. Write the code to build the necessary pipeline incorporating this process
3. Run the pipeline!

### Defining the New Nuclear Segmentation Process

In order to be integratable into a GIANI pipeline, a process must be written as an extension of the [MultiThreadedProcess](https://github.com/djpbarry/IAClassLibrary/blob/master/src/main/java/net/calm/iaclasslibrary/Process/MultiThreadedProcess.java) class. Below is a template outlining what this code should look like:

```java
import net.calm.iaclasslibrary.IO.BioFormats.BioFormatsImg;
import net.calm.iaclasslibrary.Process.MultiThreadedProcess;

import java.util.Properties;

public class NewNuclearSegmentationProcess extends MultiThreadedProcess {

    public NewNuclearSegmentationProcess(MultiThreadedProcess[] inputs) {
        super(inputs);
    }

    public void setup(BioFormatsImg img, Properties props, String[] propLabels) {
        this.img = img;
        this.propLabels = propLabels;
        this.props = props;
    }

    public void run() {
        //Add code to generate nuclear segmentation
    }

    public NewNuclearSegmentationProcess duplicate() {
        NewNuclearSegmentationProcess newProcess = new NewNuclearSegmentationProcess(this.inputs);
        this.updateOutputDests(newProcess);
        return newProcess;
    }
}
```
### Defining the GIANI Pipeline

Once your new process has been defined, it needs to be integrated into the GIANI pipeline. This is achieved by extending GIANI's [PipelineBuilder](https://github.com/djpbarry/Giani/blob/master/src/main/java/net/calm/giani/GIANI/PipelineBuilder.java) class and overriding the buildFullPipeline method - an example is shown below:

```java
import mcib3d.geom.Objects3DPopulation;
import net.calm.giani.GIANI.PipelineBuilder;
import net.calm.iaclasslibrary.IO.BioFormats.BioFormatsImg;
import net.calm.iaclasslibrary.Process.MultiThreadedProcess;
import net.calm.iaclasslibrary.Process.ProcessPipeline;

import java.util.Properties;

public class ExtendedPipelineBuilder extends PipelineBuilder {

    public static NewNuclearSegmentationProcess getNewNuclearSegmentationProcess(Properties props, MultiThreadedProcess[] inputs) {
        NewNuclearSegmentationProcess process = new NewNuclearSegmentationProcess(inputs);
        process.setup(new BioFormatsImg(), props, new String[]{});
        return process;
    }

    public ProcessPipeline buildFullPipeline(Properties props, Objects3DPopulation cells) {
        ProcessPipeline pipeline = new ProcessPipeline();

        pipeline.addProcess(PipelineBuilder.getDefaultNucFilteringProcess(props));
        pipeline.addProcess(PipelineBuilder.getDefaultNucTopHatFilteringProcess(props, new MultiThreadedProcess[]{
                pipeline.getProcess(0)}));
        pipeline.addProcess(ExtendedPipelineBuilder.getNewNuclearSegmentationProcess(props,
                new MultiThreadedProcess[]{pipeline.getProcess(1)}));
        pipeline.addProcess(PipelineBuilder.getDefaultCellFilteringProcess(props));
        pipeline.addProcess(PipelineBuilder.getDefaultCellSegmenter(props,
                new MultiThreadedProcess[]{
                        pipeline.getProcess(2), pipeline.getProcess(3)
                }, cells));
        pipeline.addProcess(PipelineBuilder.getDefaultMeasure(props,
                new MultiThreadedProcess[]{
                        pipeline.getProcess(2), pipeline.getProcess(4)
                }, cells));
        return pipeline;
    }
}
```

### Running the Pipeline

Finally, we need to execute the pipeline, like so:

```java
import mcib3d.geom.Objects3DPopulation;
import net.calm.giani.GIANI.PipelineExecutor;
import net.calm.giani.gianiparams.GianiDefaultParams;
import net.calm.iaclasslibrary.IO.PropertyWriter;
import net.calm.iaclasslibrary.Process.ProcessPipeline;

import java.io.File;
import java.util.Properties;

public class Main {
    public static void main(String[] args) {
        Properties props = new GianiDefaultParams();
        try {
            PropertyWriter.loadProperties(props, null, new File(args[0]));
        } catch (Exception e) {
            System.out.println("Failed to load properties file.");
        }
        ProcessPipeline pipeline = (new ExtendedPipelineBuilder()).buildFullPipeline(props, new Objects3DPopulation());
        PipelineExecutor exec = new PipelineExecutor(pipeline, props);
        exec.start();
        try {
            exec.join();
        } catch (InterruptedException e) {
            System.out.println("Pipeline execution interrupted - aborting.");
        }
    }
}
```

***

**Go back to [Running GIANI on a HPC Cluster](https://github.com/djpbarry/Giani/wiki/Running-GIANI-on-a-HPC-Cluster)**