# Home-SOC-Environment

# Laboratorio SIEM y Monitoreo con Wazuh

## 1. Arquitectura del Laboratorio
* **Hipervisor:** VMware Workstation
* **Servidor SIEM:** Wazuh (OVA)
* **Recursos asignados:** 4GB RAM / 2 vCPUs
* **Red:** NAT

## 2. Despliegue del Servidor Wazuh
Se importó la imagen OVA oficial de Wazuh en VMware Workstation. 
Una vez iniciada la VM, se verificó la asignación de la dirección IP e interfaz web de administración.

### Evidencias:
![Dashboard Inicial]<img width="1865" height="935" alt="image" src="https://github.com/user-attachments/assets/9c9a0e9c-65cd-45d0-b223-0775e78c63f3" />

## 3. Despliegue del Agente de Monitoreo
Se configuró e instaló el agente de Wazuh en un nodo objetivo ([Windows/Linux]) para enviar telemetría en tiempo real hacia el servidor SIEM.

### Evidencias:
![Instalación Agente]<img width="429" height="133" alt="image" src="https://github.com/user-attachments/assets/6b1e0ea5-f2f4-4dc4-aaf8-2dc1291089fc" />

![Agente Activo en Dashboard]<img width="1863" height="437" alt="image" src="https://github.com/user-attachments/assets/1568f76a-0793-44de-bb9c-08c759d7d0a7" />


