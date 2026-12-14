# MDK Forge 1.20.1 — branch de estudo

Esta branch **não tem relação com o código do Roundabout**. É o MDK oficial do Forge para Minecraft 1.20.1, só para estudar o básico de modding.

- Origem: `MinecraftForge/MinecraftForge`, branch `1.20.1`, pasta `mdk/` (commit `c974df5`, 08/11/2026, "Update MDK to use FG7")
- Forge: `47.4.29` (definido em `gradle.properties` → `forge_version`)
- ForgeGradle 7, Gradle 9.8.2 (wrapper), Java 17

## Como rodar
1. Tenha o **JDK 17** instalado.
2. Abra esta pasta no IntelliJ IDEA (Import → `build.gradle`) e espere o Gradle sincronizar.
3. Rode a configuração `runClient` (ou `./gradlew runClient` no terminal).

Se o Gradle reclamar que a versão do Forge não existe, troque `forge_version` em `gradle.properties` pela versão mais recente listada em https://files.minecraftforge.net (1.20.1).

## Ordem de estudo sugerida
1. `src/main/java/com/example/examplemod/ExampleMod.java` — a classe principal (`@Mod`), registro de bloco/item/aba e eventos.
2. `src/main/java/com/example/examplemod/Config.java` — arquivo de configuração.
3. `src/main/resources/META-INF/mods.toml` — a "carteira de identidade" do mod.
4. `gradle.properties` e `build.gradle` — versões e build.

Depois disso, volte para o Roundabout (branch `master`) e compare: lá o mesmo registro é feito em `forge/.../registry/` e `fabric/.../registry/`.
