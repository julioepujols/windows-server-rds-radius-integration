# HOW TO - Windows Server RDS and Cisco RADIUS Integration

> Guía reproducible para Windows Server 2022, Hyper-V, PNETLab y Cisco IOS 15.4(1)T.  
> Repositorio: https://github.com/julioepujols/windows-server-rds-radius-integration

[FLAG LAB] Procedimiento exclusivo para un laboratorio académico aislado. Sustituya los marcadores `<REDACTED>` localmente y no publique secretos.

## 1. Objetivo

Configurar:

1. Active Directory y DNS.
2. Página personalizada en IIS.
3. RDP RemoteApp clásico.
4. RD Web Client HTML5.
5. NPS/RADIUS con niveles Cisco 15 y 1.
6. SSH y AAA en un router Cisco.
7. Pruebas desde un cliente Windows.

## 2. Direccionamiento

| Equipo | Interfaz | IP/máscara | Gateway | DNS |
|---|---|---:|---:|---:|
| JULIO-SERVER | Ethernet | `10.25.69.10/24` | `10.25.69.1` | `10.25.69.10` |
| CLIENT01 | Ethernet | `10.25.69.50/24` | `10.25.69.1` | `10.25.69.10` |
| R1 | Ethernet0/0 | `10.25.69.1/24` | N/A | N/A |
| Host | vEthernet (Lab-HyperV) | `10.25.69.254/24` | N/A | N/A |

## 3. Active Directory y cliente

[VERSIÓN-DEPENDIENTE: Windows Server 2022 build 20348]

```powershell
Install-WindowsFeature AD-Domain-Services,DNS -IncludeManagementTools
```

Después de promover el servidor al dominio `julio.local`, valide:

```powershell
Get-ADDomain | Select-Object DNSRoot,NetBIOSName,DomainMode,PDCEmulator
Get-Service NTDS,DNS,Netlogon | Select-Object Name,Status,StartType
```

Cree la OU y los grupos:

```powershell
New-ADOrganizationalUnit -Name "LAB-RADIUS" -Path "DC=julio,DC=local"

New-ADGroup -Name "GG_RADIUS_NIVEL15" -GroupScope Global -GroupCategory Security `
  -Path "OU=LAB-RADIUS,DC=julio,DC=local"

New-ADGroup -Name "GG_RADIUS_NIVEL1" -GroupScope Global -GroupCategory Security `
  -Path "OU=LAB-RADIUS,DC=julio,DC=local"

New-ADGroup -Name "GG_REMOTEAPP_USERS" -GroupScope Global -GroupCategory Security `
  -Path "OU=LAB-RADIUS,DC=julio,DC=local"
```

Cree `radius15`, `radius1` y el usuario autorizado para RemoteApp. Asigne cada cuenta solamente a su grupo correspondiente.

Una CLIENT01 al dominio:

```powershell
Add-Computer -DomainName "julio.local" -Credential "JULIO\Administrator" -Restart
```

Verifique:

```powershell
Test-ComputerSecureChannel -Verbose
nltest /dsgetdc:julio.local
```

## 4. IIS y DNS

```powershell
Install-WindowsFeature Web-Server -IncludeManagementTools
Import-Module WebAdministration
Get-Website | Format-Table Name,State,PhysicalPath,Bindings -AutoSize
```

Publique `index.html` en la ruta física del sitio predeterminado y cree el registro DNS:

```powershell
Add-DnsServerResourceRecordA -ZoneName "julio.local" -Name "portal" `
  -IPv4Address "10.25.69.10"
```

Pruebas:

```powershell
Resolve-DnsName portal.julio.local
Invoke-WebRequest -Uri "http://portal.julio.local" -UseBasicParsing |
  Select-Object StatusCode
```

## 5. Deployment RDS y RemoteApp

Ruta utilizada:

```text
Server Manager
-> Manage
-> Add Roles and Features
-> Remote Desktop Services installation
-> Quick Start
-> Session-based desktop deployment
```

[VERSIÓN-DEPENDIENTE: Windows Server 2016/2019/2022] Los nombres y la ubicación exacta de las pantallas pueden variar.

Valide los roles:

```powershell
Get-WindowsFeature RDS-Connection-Broker,RDS-RD-Server,RDS-Web-Access |
  Format-Table DisplayName,InstallState -AutoSize

Import-Module RemoteDesktop
Get-RDServer -ConnectionBroker "julio-server.julio.local"
```

Publique Edge como RemoteApp para abrir IIS:

```powershell
New-RDRemoteApp `
  -CollectionName "QuickSessionCollection" `
  -Alias "PortalIIS" `
  -DisplayName "Portal IIS - Julio" `
  -FilePath "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" `
  -CommandLineSetting Require `
  -RequiredCommandLine "--app=http://portal.julio.local" `
  -ShowInWebAccess $true `
  -ConnectionBroker "julio-server.julio.local"
```

## 6. RD Gateway y RD Web Client

Cree un certificado de laboratorio con EKU de Server Authentication:

```powershell
$Cert = New-SelfSignedCertificate `
  -DnsName "julio-server.julio.local","julio-server" `
  -CertStoreLocation "Cert:\LocalMachine\My" `
  -FriendlyName "LAB-RDS-IIS-julio-server" `
  -Type SSLServerAuthentication `
  -KeyAlgorithm RSA `
  -KeyLength 2048 `
  -HashAlgorithm SHA256 `
  -KeyExportPolicy Exportable `
  -NotAfter (Get-Date).AddYears(3)
```

Integre RD Gateway y publique el cliente HTML5 con el paquete compatible con su build.

Verifique:

```powershell
Get-Service TSGateway
Get-RDWebClientPackage
Get-RDRemoteApp -CollectionName "QuickSessionCollection"
```

Accesos esperados:

```text
RemoteApp clásico: https://julio-server.julio.local/RDWeb
RD Web Client:     https://julio-server.julio.local/RDWeb/webclient
```

## 7. NPS/RADIUS

```powershell
Install-WindowsFeature NPAS -IncludeManagementTools
netsh nps add registeredserver
Restart-Service IAS
```

En `nps.msc` cree el RADIUS Client:

```text
Friendly name: R1
Address:       10.25.69.1
Vendor:        RADIUS Standard
Shared secret: <REDACTED>
```

Cree dos Network Policies:

| Política | Condición | Access | Método | Service-Type | Vendor-Specific |
|---|---|---|---|---|---|
| `NP_RADIUS_NIVEL15` | `JULIO\GG_RADIUS_NIVEL15` | Grant | PAP/SPAP | NAS Prompt User | `shell:priv-lvl=15` |
| `NP_RADIUS_NIVEL1` | `JULIO\GG_RADIUS_NIVEL1` | Grant | PAP/SPAP | NAS Prompt User | `shell:priv-lvl=1` |

Marque `Ignore user account dial-in properties` o deje cada cuenta en `Control access through NPS Network Policy`.

## 8. Router Cisco: SSH y AAA

Use la plantilla sanitizada de `configurations/R1-AAA-RADIUS-sanitized.cfg`.

Bloque esencial:

```cisco
aaa new-model
!
radius server NPS
 address ipv4 10.25.69.10 auth-port 1812 acct-port 1813
 key <REDACTED>
!
ip radius source-interface Ethernet0/0
!
aaa group server radius NPS-GROUP
 server name NPS
!
aaa authentication login VTY_AUTH group NPS-GROUP local
aaa authorization exec VTY_AUTHZ group NPS-GROUP local if-authenticated
aaa accounting exec VTY_ACCT start-stop group NPS-GROUP
aaa accounting commands 1 VTY_CMD1 start-stop group NPS-GROUP
aaa accounting commands 15 VTY_CMD15 start-stop group NPS-GROUP
!
line vty 0 4
 login authentication VTY_AUTH
 authorization exec VTY_AUTHZ
 accounting exec VTY_ACCT
 accounting commands 1 VTY_CMD1
 accounting commands 15 VTY_CMD15
 transport input ssh
```

Mantenga una cuenta local de recuperación y una `enable secret` distinta del shared secret RADIUS.

## 9. Debug y verificación

En el router:

```cisco
terminal monitor
debug aaa authentication
debug aaa authorization
debug radius
show aaa servers
show aaa sessions
```

Detenga los debugs al terminar:

```cisco
undebug all
```

Prueba del servidor NPS:

```cisco
test aaa group NPS-GROUP radius15 <PASSWORD_LOCAL> legacy
test aaa group NPS-GROUP radius1 <PASSWORD_LOCAL> legacy
```

No muestre contraseñas en el video.

## 10. SSH desde CLIENT01

IOS 15.4 puede ofrecer algoritmos heredados. Use la excepción incluida en `configurations/ssh-config-client01.example` solamente para la IP del laboratorio.

```powershell
ssh radius15@10.25.69.1
ssh radius1@10.25.69.1
```

Dentro del router:

```cisco
show users
show privilege
```

Resultados requeridos:

```text
radius15 -> privilege 15
radius1  -> privilege 1
```

## 11. Troubleshooting mínimo

### RADIUS Access-Reject

En el servidor:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=6273;StartTime=(Get-Date).AddMinutes(-10)} |
  Select-Object -First 3 TimeCreated,Message
```

- Reason 65: propiedad Dial-in en Deny.
- Reason 48: ninguna Network Policy coincide.
- Todos obtienen nivel 15: `Service-Type` quedó en `Administrative`; usar `NAS Prompt User`.

### SSH no negocia

```text
no matching key exchange method found
```

Aplique la configuración de compatibilidad por host y no de forma global.

### RemoteApp no abre

Valide DNS, certificado, collection, usuario autorizado y servicios RDS antes de reinstalar roles.

## 12. Evidencia requerida

El video debe mostrar:

1. Topología con nombre y matrícula.
2. Fecha y hora.
3. Rostro y voz.
4. IIS directo.
5. RemoteApp clásico.
6. RD Web Client HTML5.
7. `show aaa servers` y `show aaa sessions`.
8. SSH con nivel 15 y nivel 1.
9. Logs/debug sin exponer secretos.
