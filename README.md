<!-- Remove below in src/markdown/Header.j2.md not in README.md -->

# RenderCV Pipeline

Are you ready to revolutionize the way you manage and craft your CVs and resumes?

Picture this:

1.  You simply update your `src/John_Doe_CV.yaml` input file and push the changes.
2.  Then, a pipeline generates a new PDF and Markdown from it and uploads it to the repository.
3.  When you are done with your work, you can create a new release on GitHub, tagging your CV with something like `v2024.04`. The pipeline will automatically add the PDF and its $\LaTeX$ source as assets to the release.
4.  You have successfully created your CV pipeline, and all the history is in safe hands and reproducible.

**How to start?**

1.  [Click here](https://github.com/new?template_name=rendercv-pipeline&template_owner=sinaatalay) to create your CV repository based on this `rendercv-pipeline` template repository.
2.  Edit either
    -  the `src/John_Doe_CV.yaml` file, or
    -  the contents of `src/markdown` or `src/classic` directories
    
    and push. Then, see the magic happen.

**Some tips**

-  Learn more about [RenderCV](https://github.com/sinaatalay/rendercv) to understand what you can do with this tool.
-  Edit and preview your CV in your browser without installing anything by creating a codespace. Click the <> **Code** button, then click the **Codespaces** tab, and then click **Create codespace on main**. The environment will be ready for RenderCV usage. Update `.vscode/launch.json` to point to your YAML file and press `F5` to run RenderCV in the browser.

<!-- Remove above in src/markdown/Header.j2.md not in README.md -->
# Sofia Biurganovskaia's CV

- Phone: +49 1525 9003023
- Email: [biurganovskaia@gmail.com](mailto:biurganovskaia@gmail.com)
- Location: Berlin, Germany
- GitHub: [SonyaBurg](https://github.com/SonyaBurg)
- LinkedIn: [sofia-biurganovskaia](https://linkedin.com/in/sofia-biurganovskaia)
- Telegram: [re_discoo](https://t.me/re_discoo)


# Summary

Backend engineer at JetBrains building and operating JVM services (Java 21, Spring, Kafka) on Kubernetes; background in compilers (Kotlin compiler plugin) and OS internals.

# Education

## ITMO University, BS in Computer Science

- 2021 – 2023
- Transferred to Neapolis University Paphos (JetBrains program).

## Neapolis University Paphos, BS in Applied Computer Science JetBrains Program

- 2023 – 2025

# Awards and Scholarships

JetBrains Scholarship in Neapolis University Paphos

# Work Experience

## JetBrains, Site Reliability Engineer (20%, in parallel with main role)

- Nov 2026 – present
- Berlin, Germany
- Contribute to the SRE team: Kubernetes infrastructure managed with Terraform and Helm.
- Work with Kyverno policies for Kubernetes clusters.

## JetBrains, Software Engineer (Backend) at JetBrains Academy

- Jan 2026 – present
- Berlin, Germany
- Primary engineer responsible for maintaining and operating JetBrains Academy backend services.
- Design, develop, and maintain Spring-based services running on Kubernetes in GCP and AWS.
- Own service reliability: monitoring and alerting with Prometheus and Grafana, incident investigation, and database maintenance.
- Remediated JDK trust-store vulnerabilities (compromised CA chains enabling TLS MITM) across 7 services by introducing a shared Java 21 base image on a patched Amazon Corretto release, built in CI and published to a private registry for Jib-based deployments. A follow-up vulnerability wave was then resolved by simply rebuilding the base image and services.
- Build and support event-driven integrations using Kafka.

## JetBrains, Intern, then Junior Developer at JetBrains Academy

- Mar 2024 – Dec 2025
- Paphos, Cyprus
- Developed and maintained features of the JetBrains Academy IntelliJ plugin.
- Added [integration of JetBrains Academy plugin with Rider IDE and Unity Editor](https://drive.google.com/file/d/1WoW1RgmzC_QNE1PJSZ3Bqexz9DNVAvin/view?usp=sharing).
- As a junior, started contributing to the design and development of Spring-based backend services.

## Hyperskill, Educational content creator

- Feb 2023 – Feb 2024
- Paphos, Cyprus
- Created and reviewed programming courses for the Hyperskill platform.

# Projects

## [Constant evaluation in Kotlin](https://drive.google.com/file/d/1AD9tS-M0FZX2eGw5dcnHjX_YyEh3BLGl/view?usp=sharing)

- Sept 2024
- Developed a [plugin](https://github.com/SonyaBurg/kotlin-constexpr-support) for the backend of Kotlin Compiler that allows evaluation of constant expressions at compile-time.

## Custom bootloader and kernel

- May 2024
- Developed a custom bootloader and a custom kernel from scratch for the operating systems course.
- Tools Used: C, Assembly, QEMU

## [ISP](https://github.com/SonyaBurg/isp)

- Jan 2024
- Developed an internet provider from scratch with BGP, NAT, DHCP, DNS using BIRD, FRRouting, iptables, and dnsmasq. Supports IPv4 and IPv6.

# Technologies

- Languages: Kotlin, C/C++, Java, Python
- Technologies: Spring, Kafka, PostgreSQL, Docker, Kubernetes, Helm, Terraform, Kyverno, GCP, AWS, Prometheus, Grafana, Git, Gradle, CI/CD
# Selected Schools and Workshops

## JetBrains, AI Hackathon

- Sept 2025
- Built a voice-controlled AI assistant for IntelliJ-based IDEs: users talk to an agent that performs IDE actions, edits code, and runs Git operations on their behalf.

## JetBrains, AI Hackathon

- Feb 2025
- Over the course of the hackathon we developed multiple [AI-driven features](https://github.com/JetBrains/educational-plugin/tree/ai-hackathon-features) integrated into IDE environment, allowing stacktrace explanation in a human-readable language and code refactoring of a learner's solution.

## JetBrains, Concurrent programming intensive course

- May 2023 – June 2023

## Wargaming, Forge, Maintenance course

- Mar 2024 – June 2024
- Passed with a [certificate of successful completion](https://drive.google.com/file/d/1p-x37Ugsu4JONwdZj5UdreDqEqGhXrW3/view?usp=sharing)

# Miscellaneous

- Work authorization: EU Blue Card holder (Germany), no visa sponsorship required
- English level C1 ([IELTS 8.0](https://drive.google.com/file/d/1d7x1HtVZTvp45cFnm_21eMtTf5pq8atW/view?usp=sharing), taken in Feb 2025)
- French level B2
- German level B1 in progress
