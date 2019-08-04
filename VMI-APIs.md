This page summarize the state of VMI API currently provided by the hypervisors

# Xen

https://wiki.xenproject.org/wiki/Virtual_Machine_Introspection


- Accessing the VM's hardware state
  - get number of VCPUs: ✅
  - get maximum gfn: ✅
  - pause/resume: ✅
  - r/w physical memory: ✅
  - r/w virtual memory: ✅
  - r/w VCPU registers: ✅
- Intercept VM's hardware events
  - control registers: ✅
  - extended control registers: ✅
  - debug registers: ✅
  - MSR: ✅
  - singlesteps: ✅
  - interrupts: ✅
  - descriptors: ✅
  - hypercalls: ✅
  - CPUID: ✅
  - memory: ✅
  - alternate EPTs: ✅
- Utilities:
  - foreign mapping: ✅
  - exception injection: ✅