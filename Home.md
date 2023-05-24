# GalaxyLRN

Galaxy LRN (https://galaxy-lrn.org) is a Galaxy environment designed for use by the CDC
Laboratory Response Network (LRN) to perform whole genome sequencing analyses for rapid
detection of biothreats and novel infectious agents.

This document provides the details for using the Galaxy LRN environment, specifically for
running the various Galaxy PIMA workflows. A level of experience using Galaxy is assumed.
The Galaxy Training Network (GTN) provides many useful training materials for those just
getting started with using Galaxy (https://galaxyproject.org/scientist/).

Directing your browser to https://galaxy-lrn.org for the first time will display the page where
you can login ( Figure 1). Galaxy LRN accounts are created by the administrator, so you should
have received your login and temporary password via email before attempting to login.
Contact the Galaxy LRN administrator if you do not yet have an account.


![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/97ee8bf7-6550-4ab9-8a87-8bddb6faf609)

The main Galaxy page (Figure 2) will be presented after login. It consists of 3 panels; the tool
panel is on the left, the center panel is the main activity interface, and the current history is on
the right. You can select tools from the tool panel and specify input parameters, execute them,
and view results in the center panel. The history panel records everything you do.

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/e165165f-20a9-47a7-8abd-4f80713ced05)


The Galaxy LRN toolset includes all the tools used within the various Galaxy PIMA workflows
discussed below. Galaxy LRN contains additional useful tools for analysis tasks, and more tools
can be installed by the administrator from the Galaxy Tool Shed
(https://toolshed.g2.bx.psu.edu).


The Galaxy tool panel is divided into sections, and many of the PIMA tools are available in the
Nanopore section. Clicking a tool section displays the tools that are available within that
section (Figure 3).

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/0691cc7f-1bbc-45f3-8c8d-f7f49985e503)


The tool panel includes a search box. Entering a search string will filter the tool panel to those
tools whose names match the search string (Figure 4).

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/bbf26d7a-d152-4cf4-b1a6-659b78671937)

Most tools analyze data in some way, so Galaxy provides many options for importing data files
for analysis. The Upload Data button is available in the tool panel, just below the search box
(Figure 5)

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/9effab14-33f1-4322-a534-c390db20e9c2)

Clicking the Upload Data button displays the upload form which allows you to browse and
select datasets from your local computer, paste data, drag-and-drop local files, or paste URLs
for downloading data from remote online data stores. The Galaxy Training Network’s Get Data
tutorial https://training.galaxyproject.org/training-material/topics/galaxyinterface/
tutorials/get-data/slides-plain.html provides options and details for getting data into
Galaxy. Figure 6 shows the upload form where we’ve selected a data file from our local
computer, a gzipped ONT fastqsanger sample named 411a2.fastq.gz. Make sure to select the
data format for the file, which will most often be fastqsanger for fastq files.

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/6da9f546-ee79-4672-b743-98f7affe7e9f)

Click the Start button in the upload form to initiate the upload. The selected data file will be
added to the history (Figure 7).

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/6f4fc8e7-4648-45b2-9a0b-24460a14f0c6)

Now that we have a data file that we can analyze, let’s give our history an appropriate name so
we can differentiate it from other histories we may create later. We’ll use the name of the
sample for this discussion, but any name can be used. Click the pencil icon next to the history
name, which is currently the default name Unnamed history. Enter the name and click the
Save button (Figure 8).

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/e8d02d34-3e23-467e-b7a8-e854358612d2)

The various Galaxy PIMA workflows requires several inputs in addition to the sample. All these
additional inputs are contained within a Galaxy LRN data library. Galaxy LRN data libraries
provide a way to conveniently store and share data files for analysis. The Galaxy Data Libraries
tutorial (https://galaxyproject.org/data-libraries/#) provides information about using data
libraries.

Select the Data Libraries option from the Shared Data menu in the top menu bar (Figure 9).

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/de588a45-f806-4bbf-94d5-78cd00121a33)

Figure 10 shows the Galaxy LRN Data Libraries page, which currently consists of 4 data libraries:
PIMA ONT workflow inputs, PIMA Illumina workflow inputs, PIMA ONT LRNRisk workflow
inputs and PIMA Illumina LRNRisk workflow inputs. Click the data library name to browse the
contents.

![image](https://github.com/tuc289/GalaxyLRN_workshop/assets/62360632/682a923a-dabf-4ca9-820c-682f134fea3f)

The LRNRisk workflows are extended versions of the PIMA workflows that include the LRNRisk
analysis. We’ll discuss these workflows later and focus the discussion in this section on the
PIMA ONT workflow.



