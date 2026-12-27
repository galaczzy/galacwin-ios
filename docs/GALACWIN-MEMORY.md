# Memory+ en GalacWin 14

En **Ajustes → Memory+ · GalacWin 14** puedes consultar los datos locales sin conexión, antes de activar JIT. El indicador **Activo** solo aparece si la firma del proceso incluye el permiso. Si la firma no se puede leer, se muestra **Sin verificar**. El perfil instalado indica lo que Apple permite firmar. El límite estimado suma la memoria que usa el proceso y la que iPadOS informa como disponible en ese momento. La cifra puede cambiar.

## Solicitud opcional

Si aparece **Inactivo**, comprueba si el perfil ya lo permite. **Consultar perfil en Apple** obtiene un perfil de Apple sin cambiar las capacidades ni instalarlo. **Solicitar Memory+** pide confirmación, comprueba el perfil y solicita el cambio solo si falta el permiso. Ambas opciones usan la cuenta que firmó esta instalación. La solicitud se detiene si la app y su perfil no identifican al mismo equipo y al mismo App ID explícito. No crea identificadores ni modifica extensiones.

La sesión temporal usa el cliente de firma de GalacWin. Contacta a Apple y a los servicios externos de anisette indicados en AppleSignIn.swift para obtener cabeceras del dispositivo. La sesión de Memory+ no se guarda en el llavero y no activa la renovación automática. La sección Signing es independiente. No compartas tu contraseña, códigos, archivos de emparejamiento ni perfiles.

Si el nuevo perfil concede Memory+, el ejecutable instalado todavía conserva la firma anterior. Vuelve a firmar el mismo IPA con un perfil actualizado y un instalador que preserve este permiso. Usa la misma cuenta y el mismo identificador para actualizar sobre la instalación existente. **Nunca elimines la app para este paso.** Si vuelve a aparecer Inactivo con el perfil permitido, revisa la firma del instalador. Repetir la solicitud no cambia la firma.

## Alcance

El límite ampliado depende de iPadOS y del dispositivo. El espacio de direcciones virtuales, el espacio para JIT y los recursos de Metal tienen restricciones distintas. El resumen local separa los fallos observados sin atribuirles una causa común. El resumen completo puede contener nombres de juegos o rutas. Revisa su contenido antes de compartirlo.

## Procedencia

La función se implementó sobre el cliente de firma GPL de este proyecto. Se consultaron la [guía de Madeira](https://github.com/willfaust/Madeira/blob/d849f5cfa2c3523fc0fd9b75fc653f521cb30b19/docs/guides/17-memory-plus.md) y el flujo de [GetMoreRam](https://github.com/hugeBlack/GetMoreRam/tree/f9f483bcc280256592b5fec78663371b1f70a6a3). No se incorporaron código, binarios ni dependencias de GetMoreRam.

Apple documenta el [permiso de memoria](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.kernel.increased-memory-limit) y la [relación entre perfil y firma](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles). Las pruebas en macOS usan perfiles y respuestas simulados. La aceptación de Apple, la firma posterior y el inicio de un juego requieren comprobaciones independientes en el dispositivo.
