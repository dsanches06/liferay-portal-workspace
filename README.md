# Liferay Workspace - Projetos Web

Repositório de desenvolvimento em **Liferay Portal 7.4 CE (GA132)** utilizando o **Liferay Workspace**, **Gradle** e **Blade CLI**.

## 📋 Pré-requisitos

* **Java JDK 21 (LTS)** (`jdk-21.0.12.1` ou superior na linha 21)
* **Blade CLI** instalado e configurado no `PATH`
* **Liferay Portal 7.4 CE** (gerido via Gradle / Tomcat Catalina)

## ⚙️ Configuração do Ambiente (Após `git clone`)

1. **Clonar o repositório:**
   ```bash
   git clone https://github.com
   cd liferay-workspace
   ```

2. **Configurar o caminho do Java 21 no Gradle:**
   Este projeto está configurado para compilar com o **JDK 21**. Abra o ficheiro `gradle.properties` na raiz do workspace e ajuste o caminho da propriedade abaixo caso o seu JDK 21 esteja instalado numa pasta diferente (Windows, Linux ou macOS):
   ```properties
   org.gradle.java.home=C:/Program Files/Java/jdk-21.0.12.1
   ```

3. **Inicializar o servidor Tomcat (Catalina):**
   *(Necessário apenas na primeira configuração local para descarregar e extrair a pasta `bundles/`)*
   ```bash
   blade server init
   ```

4. **Garantir o Java 21 no Tomcat (Caso tenha outra versão do Java como padrão no sistema):**
   Abra ou crie o ficheiro `setenv.bat` (Windows) ou `setenv.sh` (Linux/macOS) dentro de `bundles/tomcat-*/bin/` e defina a variável `JAVA_HOME` no topo:
   ```bat
   set "JAVA_HOME=C:\Program Files\Java\jdk-21.0.12.1"
   ```

## 📦 Estrutura e Módulos do Projeto

* **`modules/meu-portfolio`**: Aplicação/portlet dedicada à apresentação de projetos, competências e experiência profissional.
* **`modules/travel-world`**: Aplicação/portlet focada na gestão e exibição de destinos, roteiros e experiências de viagem.
* **`backup-fragments/`**: Diretoria reservada para guardar os ficheiros `.zip` exportados dos Fragmentos criados na interface web do Liferay.

## 🧩 Como Restaurar os Fragmentos

Como a pasta `bundles/` não é versionada no GitHub, os fragmentos criados pelo navegador devem ser exportados e importados manualmente:

1. Aceda ao portal local em `http://localhost:8080`.
2. No menu lateral, navegue até **Design > Fragmentos**.
3. Clique em **Importar** e carregue o ficheiro `.zip` guardado na pasta `backup-fragments/` deste repositório.

*(Nota: Sempre que criar ou alterar fragmentos no navegador, exporte novamente a coleção para `backup-fragments/` antes de fazer `git push`.)*

## 🚀 Comandos Úteis

### Iniciar e parar o servidor
```bash
# Iniciar o Tomcat (Catalina)
blade server start

# Parar o Tomcat
blade server stop
```

### Criar novos módulos
```bash
# Criar um novo MVC Portlet dentro da pasta modules/
blade create -t mvc-portlet nome-do-modulo
```

### Compilar e fazer Deploy
```bash
# Fazer deploy de todos os módulos para o servidor local
blade gw deploy

# Fazer deploy apenas do módulo meu-portfolio
blade gw :modules:meu-portfolio:deploy

# Fazer deploy apenas do módulo travel-world
blade gw :modules:travel-world:deploy
```

## 🌐 Acesso Local

Com o servidor iniciado, o portal fica disponível em:
* **URL:** `http://localhost:8080`
