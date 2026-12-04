<div align="center">
    <p align="center">
        <a href="https://github.com/cybersecurity-dev/awesome-c-programming-language">
          <img width="7%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/C_logo.svg" />
        </a>
    </p>

```mermaid
mindmap
  root((C<br/>Development<br/>Toolkit))

    Language
      C17
      C23
      Standard Library
      POSIX

    Build
      GCC
      Clang
      Make
      CMake

    Debugging
      GDB
      Valgrind
      strace
      ltrace

    Testing
      Unit Tests
      Integration Tests
      CTest

    Static Analysis
      cppcheck
      clang-tidy
      Sanitizers

    Version Control
      Git
      GitHub
      GitLab

    Documentation
      Doxygen
      Markdown
```

# [C](https://wikipedia.org/wiki/C_(programming_language)) [Development](https://wikipedia.org/wiki/C_standard_library) [Toolkit](https://wikipedia.org/wiki/C_POSIX_library)
[**`ANSI C`**](https://wikipedia.org/wiki/ANSI_C) | [**`C99`**](https://wikipedia.org/wiki/C99) | [**`C11`**](https://wikipedia.org/wiki/C11_(C_standard_revision)) | [**`C17`**](https://wikipedia.org/wiki/C17_(C_standard_revision)) | [**`C23`**](https://wikipedia.org/wiki/C23_(C_standard_revision))
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/cprogramming/new/)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
flowchart LR
    BCPL["BCPL<br/>1967"] --> B["B<br/>1969"]
    B --> C["C<br/>1972"]

    C --> C89["ANSI C / C89<br/>1989"]
    C89 --> C90["ISO C / C90<br/>1990"]
    C90 --> C95["C95<br/>1995"]
    C95 --> C99["C99<br/>1999"]
    C99 --> C11["C11<br/>2011"]
    C11 --> C17["C17<br/>2018"]
    C17 --> C23["C23<br/>2024"]

    C -. "direct descendant" .-> CPP["C++<br/>1985"]
    C -. "major influence" .-> OBJC["Objective-C<br/>1984"]
    C -. "syntax influence" .-> JAVA["Java<br/>1995"]
    C -. "syntax influence" .-> CSHARP["C#<br/>2000"]
    C -. "systems-programming influence" .-> GO["Go<br/>2009"]
    C -. "systems-programming influence" .-> RUST["Rust<br/>2015"]

    classDef ancestor fill:#ECEFF1,color:#263238,stroke:#607D8B,stroke-width:2px
    classDef core fill:#E3F2FD,color:#0D47A1,stroke:#1976D2,stroke-width:3px
    classDef standard fill:#E8F5E9,color:#1B5E20,stroke:#43A047,stroke-width:2px
    classDef influenced fill:#FFF3E0,color:#E65100,stroke:#FB8C00,stroke-width:2px

    class BCPL,B ancestor
    class C core
    class C89,C90,C95,C99,C11,C17,C23 standard
    class CPP,OBJC,JAVA,CSHARP,GO,RUST influenced
```

## 📖 Contents
- [My Awesome Lists](#my-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## Implementation of the C standard Library (libc)

### Linux
* [musl libc](https://musl.libc.org/) - [musl](https://wikipedia.org/wiki/Musl) is an implementation of the C standard library built on top of the Linux system call API, including interfaces defined in the base language standard, POSIX, and widely agreed-upon extensions. musl is lightweight, fast, simple, free, and strives to be correct in the sense of standards-conformance and safety.

* [The GNU C Library](https://www.gnu.org/software/libc/) - [glibc](https://wikipedia.org/wiki/Glibc) provides the core libraries for the GNU system and GNU/Linux systems, as well as many other systems that use Linux as the kernel. These libraries provide critical APIs including ISO C11, POSIX.1-2008, BSD, OS-specific APIs and more.

##

### My Awesome Lists
You can access the my awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing

[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors

[Thanks goes to these contributors](https://github.com/cybersecurity-dev/C-Toolkit/graphs/contributors)!

[🔼 Back to top](#c-development-toolkit)
