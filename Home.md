AWS IAM-Roles-Groups-Politics

1. an IAM user could have permissions from user itself and group too?
2. if we have permission to allow and deny over the same resource, which is going to stay?
3. what is federation identity?
4. 

🔎 2. Creación masiva de usuarios/grupos/permisos

Sí, AWS ofrece varias formas de creación masiva:

* AWS CLI / SDK: puedes usar scripts para crear usuarios y asignar permisos en lote.
* CloudFormation / Terraform: definen usuarios, grupos y roles como código.
* IAM Identity Center (antes AWS SSO): se integra con directorios corporativos (Active Directory, Azure AD, etc.) y permite aprovisionamiento masivo.
* CSV import en IAM Console: al crear usuarios, puedes subir un archivo CSV con varios usuarios.

🔎 3. Caso de uso en empresas con correo corporativo

Sí, difiere si hablas de una empresa con un directorio central (ej. todos tienen @midominio.com):
* En vez de crear usuarios IAM manuales, se suele integrar Identity Federation:
* IAM Identity Center (AWS SSO) → se conecta con Microsoft AD, Okta, Google Workspace, etc.
* Los empleados inician sesión con sus credenciales corporativas → se asignan permisos automáticamente.
* Esto evita manejar contraseñas/usuarios individuales en AWS IAM.
* Las políticas de acceso se asignan a grupos vinculados al directorio corporativo.

📌 En resumen:

Proyectos pequeños: IAM Users + Groups.
Empresas medianas/grandes: Identity Federation + IAM Identity Center.

Politica de contraseñas
definir la estructura, tamaño, contenido de las contraseños de los users, y tambien la frecuencia con la que deben ser renovadas



