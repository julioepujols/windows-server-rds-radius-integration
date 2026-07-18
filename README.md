# Windows Server RDS and Cisco RADIUS Integration

Implementación de una infraestructura de laboratorio que integra **Active Directory, DNS, IIS, Remote Desktop Services, RemoteApp, RD Web Client HTML5, NPS/RADIUS y AAA sobre Cisco IOS**.

> **Autor:** Julio Eliecer Pujols Rivas  
> **Matrícula:** 2025-0692  
> **Repositorio:** https://github.com/julioepujols/windows-server-rds-radius-integration  
> **Video demostrativo:** https://youtu.be/u7uWdcWgndM

## Objetivo

Publicar una página interna de IIS mediante **RemoteApp clásico** y **RD Web Client HTML5**, y centralizar la autenticación SSH del router Cisco mediante **NPS/RADIUS**, utilizando usuarios de Active Directory con niveles de privilegio 15 y 1.

## Topología

![Topología del laboratorio](topology/network-topology.png)

| Dispositivo | Interfaz | IP/máscara | Rol principal |
|---|---|---:|---|
| R1 | Ethernet0/0 | `10.25.69.1/24` | Gateway, SSH, AAA y RADIUS Client |
| JULIO-SERVER | Ethernet | `10.25.69.10/24` | AD DS, DNS, IIS, RDS, RD Gateway y NPS |
| CLIENT01 | Ethernet | `10.25.69.50/24` | Cliente de dominio, RemoteApp, RD Web Client y SSH |
| Host Hyper-V | vEthernet (Lab-HyperV) | `10.25.69.254/24` | Administración del segmento virtual |

La práctica utiliza la red aislada `10.25.69.0/24`. No se implementaron VLANs porque todos los componentes pertenecen al mismo segmento de laboratorio.

## Componentes implementados

- Dominio `julio.local` mediante Active Directory Domain Services.
- Resolución DNS interna para `portal.julio.local`.
- Página personalizada alojada en IIS.
- Deployment de Remote Desktop Services basado en sesiones.
- Aplicación publicada mediante RemoteApp clásico.
- Acceso a la aplicación mediante RD Web Client HTML5.
- RD Gateway y certificados de laboratorio.
- NPS registrado en Active Directory.
- RADIUS Client para el router Cisco.
- Grupos y usuarios AD para privilegios 15 y 1.
- AAA con autenticación, autorización, accounting y fallback local.
- Acceso SSH desde CLIENT01 hacia R1.

## Políticas NPS

| Política | Grupo de Active Directory | Service-Type | Cisco-AV-Pair |
|---|---|---|---|
| `NP_RADIUS_NIVEL15` | `GG_RADIUS_NIVEL15` | `NAS Prompt User` | `shell:priv-lvl=15` |
| `NP_RADIUS_NIVEL1` | `GG_RADIUS_NIVEL1` | `NAS Prompt User` | `shell:priv-lvl=1` |

`Service-Type = NAS Prompt User` permite que Cisco IOS aplique correctamente el atributo `shell:priv-lvl`. El valor `Administrative` puede elevar la sesión a nivel 15 y no debe utilizarse para la política de nivel 1.

## Validaciones realizadas

### Windows Server

```powershell
Resolve-DnsName portal.julio.local
Invoke-WebRequest http://portal.julio.local -UseBasicParsing
Get-Service NTDS,DNS,W3SVC,TSGateway,IAS
Get-ADGroupMember GG_RADIUS_NIVEL15
Get-ADGroupMember GG_RADIUS_NIVEL1
```

### Cisco IOS

```cisco
show ip interface brief
show ip ssh
show aaa servers
show aaa sessions
show users
show privilege
```

Resultados funcionales demostrados en el video:

```text
radius15 -> Current privilege level is 15
radius1  -> Current privilege level is 1
```

El usuario de nivel 1 no puede ingresar al modo de configuración global.

## Evidencia

![Portal IIS desde CLIENT01](evidence/EVID-01-portal-iis-from-client01.png)

La captura muestra la página personalizada de IIS consultada desde CLIENT01 mediante el nombre DNS `portal.julio.local`.

## Documentación

- [Guía de implementación](HOW_TO.md)
- [Informe técnico profesional en PDF](documentation/JulioEliecerPujolsRivas_2025-0692_Informe_P1.pdf)
- [Configuración Cisco sanitizada](configurations/R1-AAA-RADIUS-sanitized.cfg)
- [Configuración SSH de compatibilidad](configurations/ssh-config-client01.example)
- [Notas de seguridad](SECURITY.md)

## Estructura del repositorio

```text
windows-server-rds-radius-integration/
├── README.md
├── HOW_TO.md
├── SECURITY.md
├── documentation/
│   └── JulioEliecerPujolsRivas_2025-0692_Informe_P1.pdf
├── topology/
│   └── network-topology.png
├── configurations/
│   ├── R1-AAA-RADIUS-sanitized.cfg
│   └── ssh-config-client01.example
└── evidence/
    └── EVID-01-portal-iis-from-client01.png
```

## Consideraciones de seguridad

Las contraseñas, shared secrets, `enable secret`, hashes y claves privadas fueron sustituidos por marcadores. Las excepciones SSH basadas en SHA-1, `ssh-rsa`, AES-CBC y HMAC-SHA1 se limitan a la interoperabilidad con Cisco IOS 15.4 en un laboratorio aislado y no son apropiadas para producción.

## Demostración

Video de validación funcional, duración máxima de 8 minutos:

https://youtu.be/u7uWdcWgndM
