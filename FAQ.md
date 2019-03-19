<img src="http://www.rsdmo.org/chesterfield/pto/PublishingImages/faq.png" width="100%" />

Our FAQs are that nifty sections of our projects where we will find answers to recurring the project questions. For our [BreastScreening](https://github.com/BreastScreening) ([FAQ](https://github.com/BreastScreening/meta/wiki/FAQ)), [MIDA](https://github.com/mida-project) ([FAQ](https://github.com/mida-project/meta/wiki/FAQ)) and [MIMBCD-UI](https://github.com/MIMBCD-UI) ([FAQ](https://github.com/MIMBCD-UI/meta/wiki/FAQ)) projects, they guide us to perform common actions, such as typical configurations or fixing some issues. Please, follow the respective FAQ for each project, as it may have different Questions/Answers.

# Index

- [Datasets](https://github.com/mida-project/meta/wiki/Datasets)

- [FAQ](https://github.com/mida-project/meta/wiki/FAQ)

- [Prototypes](https://github.com/mida-project/meta/wiki/Prototypes)

## Medical Imaging

<img src="https://www.sanger.ac.uk/sites/default/files/Home_breast_cancer_1.png" width="100%">

[Medical Imaging](https://en.wikipedia.org/wiki/Medical_imaging) refers to several different technologies that are used to view the human body in order to diagnose, monitor, or treat medical conditions. The number of applications of these technologies for detecting disease in various organs continues to expand, including breast tumors and assessing the effects of disruption agents on cancer tumors.

### What format did we choose for this project?

For all [BreastScreening](https://github.com/BreastScreening), [MIDA](https://github.com/mida-project) and [MIMBCD-UI](https://github.com/MIMBCD-UI) projects, we choose the `.dcm` extension format for our medical images. The extension means that we are using the [DICOM](https://www.dicomlibrary.com/dicom/) format that is a slightly unique format as it does not only store the image pixel data (as a special attributes) but also [Datasets](https://github.com/BreastScreening/meta/wiki/Datasets), which are made up of attributes. These [Datasets](https://github.com/BreastScreening/meta/wiki/Datasets) contain critical information that must be kept within the file to ensure they are never separated from each other.

### What does DICOM means?

[DICOM](https://www.dicomlibrary.com/dicom/) stands for [Digital Imaging and Communications in Medicine](https://www.dicomlibrary.com/dicom/) and is a worldwide standard that defines how to store, exchange and transmit medical images. For instance, image devices including: (i) [X-Rays](https://en.wikipedia.org/wiki/X-ray), *e.g.*, [MammoGraphy (MG)](https://en.wikipedia.org/wiki/Mammography); (ii) [UltraSound (US)](https://en.wikipedia.org/wiki/Ultrasound); and (iii) [Magnetic Resonance Imaging (MRI)](https://en.wikipedia.org/wiki/Magnetic_resonance_imaging); utilize this standard and are the [three modalities](https://fenix.tecnico.ulisboa.pt/downloadFile/1407770020546298/franciscocalisto.pdf) used by these projects. The standard (originally named [ACR/NEMA 300](http://dicom.nema.org/medical/dicom/2017e/output/chtml/part01/sect_1.3.html)) was created to serve the purpose of medical practitioners that wanted to decode images in order to dose-plan for radiation therapy. The standard was not perfect from the get-go.

> Digital Imaging and Communications in Medicine (DICOM) is a standard for handling, storing, printing, and transmitting information in medical imaging. It includes a file format definition and a network communications protocol. The communication protocol is an application protocol that uses [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)/[IP](https://en.wikipedia.org/wiki/IP_address) to communicate between systems.

*Hu, Zhanli, Hairong Zheng, and Jianbao Gui. "A novel interactive image processing approach for DICOM medical image data." 2009 2nd International Conference on Biomedical Engineering and Informatics. IEEE, 2009.*

### How to get the project's medical images?

We have two ways to download, or access, our available medical images:

1. [Cloning](https://github.com/BreastScreening/dataset-dicom-images#clone) the [`dataset-dicom-images`](https://github.com/BreastScreening/dataset-dicom-images) repository to a local machine;

2. Following the [Orthanc Book](http://book.orthanc-server.com/users/rest.html) of the [Downloading images](http://book.orthanc-server.com/users/rest.html#downloading-images) section;

#### How to [clone](https://github.com/BreastScreening/dataset-dicom-images#clone) the [`dataset-dicom-images`](https://github.com/BreastScreening/dataset-dicom-images) repository?

1.1. Clone the project repository:

```
git clone git@github.com:BreastScreening/dataset-dicom-images.git
```

1.2. Go inside the project folder:

```
cd dataset-dicom-images/
```

#### How to download via [Orthanc Book](http://book.orthanc-server.com/users/rest.html#downloading-images) solution?

Follow this example of our own project:

```Bash
curl http://breastscreening.isr.tecnico.ulisboa.pt:8042/instances/84c8a18c-f915cb76-25281dec-844c3480-c5a75279/file > Instance.dcm
```

## Datasets

<img src="https://cdn-images-1.medium.com/max/882/1*VROTOsuunhXdUv1Kla7_yA.png" width="100%" />

Our *datasets* are a collection of data regarding several breast information acquired from patients of the [Hospital Fernando Fonseca (HFF)](http://hff.min-saude.pt/), a [Portuguese](https://www.portugal.gov.pt) ([EU](http://europa.eu/)) health institution. By working next to the [Medical Imaging Department](https://repositorio.hff.min-saude.pt/handle/10400.10/4) of [HFF](http://hff.min-saude.pt/) we achieve a highly complete and important [list of Datasets](https://github.com/BreastScreening/meta/wiki/Datasets), which we can work now supporting our [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning) algorithms, a well-known topic related to [Artificial Intelligence](https://en.wikipedia.org/wiki/Artificial_intelligence).

### Where to start knowing about how to manipulate the project's *datasets*?

We have two sources of information that are important to start understanding how *query* our datasets' information. Start from the [Technical Wiki](https://github.com/BreastScreening/dataset-mamo-patients/wiki/Technical) of the [`dataset-mamo-patients`](https://github.com/BreastScreening/dataset-mamo-patients) repository and then jump to the other [Technical Wiki](https://github.com/BreastScreening/finders-datasets/wiki/Technical) of the [`finders-datasets`](https://github.com/BreastScreening/finders-datasets) repository. That might help you with this.