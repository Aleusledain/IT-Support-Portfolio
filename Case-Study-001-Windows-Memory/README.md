# Case Study 001: Windows 11 Memory and Performance Investigation

## Project Overview
**Project Type:** Guided Hands-On IT Troubleshooting Lab  
**Operating System:** Windows 11  
**Device:** HP Laptop  
**Installed RAM:** 4 GB  
**Memory Speed:** 4800 MT/s  
**Diagnostic Tool:** Windows Task Manager

## 1. Problem Identification

During a routine system investigation, relatively high memory utilization was observed on a Windows 11 laptop.

The objective was to identify applications consuming memory, examine Windows memory-management information, and determine whether the reported utilization was affecting system performance.

## 2. Tools Used

- Windows Task Manager
- Processes tab
- Performance tab
- Memory monitoring

## 3. Troubleshooting Procedures

1. Opened Task Manager and reviewed system memory utilization.
2. Identified applications consuming the most memory.
3. Examined startup applications and disabled selected applications that did not need to launch automatically.
4. Monitored memory utilization after the startup changes.
5. Reviewed Windows memory-management metrics.
6. Evaluated the computer's actual performance during normal use.

## 4. Diagnostic Findings

### Process Memory Usage

| Process | Memory Usage |
|---|---:|
| Brave | 361 MB |
| Task Manager | 58.4 MB |
| Desktop Window Manager | 26.6 MB |
| File Explorer | 22.1 MB |

### System Memory Information

| Metric | Observed Reading |
|---|---:|
| Installed RAM | 4 GB |
| Memory in Use | 3.1 GB |
| Committed Memory | 5.3 / 9.7 GB |
| Cached Memory | 566 MB |
| Paged Pool | 321 MB |
| Non-Paged Pool | 455 MB |
| Hardware Reserved | 344 MB |

## 5. Analysis

The investigation identified Brave as the largest memory-consuming application among the processes recorded.

The system was using approximately 3.1 GB of its 4 GB installed RAM.

The committed memory reading exceeded physical RAM capacity. This is possible because Windows uses virtual memory and does not, by itself, indicate a memory malfunction.

Hardware-reserved memory was also identified, reducing the physical memory available to Windows.

## 6. Performance Assessment

Despite relatively high memory utilization, the user reported that the laptop was operating normally.

No noticeable freezing, application delays, or general sluggishness were reported during normal use.

## 7. Conclusion

The investigation identified limited physical memory capacity as a potential resource constraint.

However, the available evidence did not establish a memory leak, hardware failure, or application malfunction.

No immediate corrective action or RAM replacement was justified based on the observations.

Continued monitoring of system memory and application performance was recommended.

## 8. Skills Demonstrated

- Windows 11 system diagnostics
- Task Manager navigation
- Application resource monitoring
- Startup application management
- Basic memory-management concepts
- Technical observation and documentation
- Evidence-based troubleshooting

## 9. Lessons Learned

High memory utilization does not automatically indicate a computer performance problem.

A technician should evaluate resource utilization alongside actual user experience, collect supporting evidence, and avoid recommending unnecessary changes before establishing the cause.

---

**Note:** This project was completed as a guided hands-on troubleshooting lab on a personal Windows 11 computer. It is not a production environment or paid IT support engagement.
