# How to Run Inforensics OSINT-VM on a Proxmox Host

[Download the current .qcow2 version of OSINT-VM](https://dl.inforensics.ai/vm/)

1. Transfer the file:
   First, transfer the .qcow2 file to your Proxmox server. You can use SCP, SFTP, or any other file transfer method you're comfortable with.

2. Create a new VM:
   - In the Proxmox web interface, click on "Create VM"
   - Give your VM a name and ID
   - In the "OS" tab, select "Do not use any media"
   - In the "System" tab, ensure you select:
     - BIOS: SeaBIOS (or OVMF if the image requires UEFI)
     - Add your desired options for SCSI Controller and Qemu Agent

3. Configure resources:
   - CPU: Allocate 2 CPUs as per your specification
   - Memory: Set to 4096 MB (4GB) as per your specification
   - Hard Disk: Instead of creating a new disk, we'll import the existing one

4. Import the disk:
   After creating the VM, but before starting it:
   - Select your new VM in the Proxmox interface
   - Go to "Hardware" tab
   - Click "Add" and select "Hard Disk"
   - Choose the storage location where you uploaded the .qcow2 file
   - For "Disk size", select "Use volume" and choose your .qcow2 file
   - Set Bus/Device to "SCSI" or "VirtIO", depending on what the image expects

5. Start the VM:
   You should now be able to start the VM and it should boot from the imported disk image.

Keep in mind:
- Ensure your Proxmox host has enough free resources to allocate 4GB RAM and 2 CPUs to this VM.
- The VM might require network configuration within Proxmox, depending on your setup and the VM's requirements.
