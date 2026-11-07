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
#### Dashboard Inicial
<img width="1865" height="935" alt="image" src="https://github.com/user-attachments/assets/9c9a0e9c-65cd-45d0-b223-0775e78c63f3" />

## 3. Despliegue del Agente de Monitoreo
Se configuró e instaló el agente de Wazuh en un nodo objetivo ([Windows/Linux]) para enviar telemetría en tiempo real hacia el servidor SIEM.

### Evidencias:
#### Instalación Agente
<img width="429" height="133" alt="image" src="https://github.com/user-attachments/assets/6b1e0ea5-f2f4-4dc4-aaf8-2dc1291089fc" />

#### Agente Activo en Dashboard
<img width="1863" height="437" alt="image" src="https://github.com/user-attachments/assets/1568f76a-0793-44de-bb9c-08c759d7d0a7" />

## 4. Simulación de Eventos y Detección de Amenazas

### Escenario: Simulación de Ataque de Fuerza Bruta
Se ejecutaron múltiples intentos fallidos de autenticación en el nodo objetivo para validar la capacidad de detección en tiempo real del SIEM.

### Resultados:
* **Regla Activada:** Detección de fallos de autenticación consecutivos.
* **Táctica/Técnica MITRE ATT&CK:** T1110 (Brute Force).
* **Severidad:** Media / Alta.

### Evidencias:
#### Intentos Fallidos
<img width="784" height="287" alt="image" src="https://github.com/user-attachments/assets/03053f58-7b7e-4a5e-b4bc-6da37aaf08f8" />

#### Alerta en Wazuh
<img width="1870" height="549" alt="image" src="https://github.com/user-attachments/assets/1b29ba13-1a06-411d-a1ee-9438c979f1ce" />

#### Detalle de Regla MITRE
<img width="932" height="859" alt="image" src="https://github.com/user-attachments/assets/3f912dc7-967b-4dd3-bc3f-dbd91ae65a86" />

## 5. Implementación y Validación de Reglas Personalizadas (Custom Rules)

Para optimizar el monitoreo de cuentas privilegiadas y mitigar el ruido en el SIEM, se diseñó una regla personalizada en XML (`local_rules.xml`). El objetivo es elevar de inmediato la severidad a nivel crítico cuando se detecten ataques dirigidos específicamente al superusuario `root`.

### Configuración de la Regla XML
* **Rule ID:** `100002`
* **Severidad:** Nivel `12` (High / Critical)
* **Regla Padre / Dependencia (`if_sid`):** `2502` (Fallo repetido de autenticación syslog/PAM)
* **Patrón de coincidencia (`match`):** `root`
* **Técnica MITRE ATT&CK:** `T1110` (Brute Force)

```xml
<group name="local,syslog,sshd,custom_rules,">
  <rule id="100002" level="12">
    <if_sid>2502</if_sid>
    <match>root</match>
    <description>CUSTOM ALERT: Intentos de fuerza bruta detectados contra la cuenta ROOT por SSH</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
