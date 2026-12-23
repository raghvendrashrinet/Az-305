### Azure agents
  -  Azure monitoring 
       - AMA ( az monitoring agent installed o n windos /linus vm , azure arc enable on prem servers)
	     - DCR ( are configured and push in ama , which in turn collects the logs)
          - DCR data collection rules (what to collect and how to collect)
	   
	   
- Backup agents
  On-premises servers / VMs (file & folder or system state):
   - MARS -- Microsoft Azure Recovery Services (MARS) agent
   
   On-premises workloads (Hyper-V, VMware, SQL, Exchange, SharePoint):
   - MABS/DPM  : Microsoft Azure Backup Server (MABS) or System Center Data Protection Manager (DPM) server (which uses protection agents on the target hosts) to stage backups locally before copying them to Azure.
