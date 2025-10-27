# rpm-building
Install packages
```bash
sudo dnf install rpm-build rpmdevtools make gcc wget tar gnupg2 git -y
```
Setup RPM dev environment
```bash
rpmdev-setuptree
```
Run below command to setup the build enviornment. it will create folder `~/rpmbuild/`
```bash
rpmdev-setuptree
```
Download figlet source
```bash
cd ~/rpmbuild/SOURCES
wget http://ftp.figlet.org/pub/figlet/program/unix/figlet-2.2.5.tar.gz
```
Create the SPEC file.
```bash
cd ~/rpmbuild/SPECS
rpmdev-newspec figlet
```
Now edit the figlet.spec and add replace the file content with below.
```bash
Name:           figlet
Version:        2.2.5
Release:        1%{?dist}
Summary:        Program for making large letters out of ordinary text
License:        BSD
URL:            http://www.figlet.org/
Source0:        %{name}-%{version}.tar.gz
BuildRequires:  make gcc

%description
FIGlet prints text banners in various typefaces composed of letters made up
of conglomerations of smaller ASCII characters.

%prep
%setup -q

%build
make

%install
mkdir -p %{buildroot}/usr/bin
mkdir -p %{buildroot}/usr/share/man/man6
install -m 0755 figlet %{buildroot}/usr/bin/figlet

%files
/usr/bin/figlet

%changelog
* Sun Oct 26 2025 Karan <test@example.com> - 2.2.5-1
- Initial RPM build for figlet
```
Now build the RPM
```bash
rpmbuild -ba ~/rpmbuild/SPECS/figlet.spec
```
Check the created RPM on this directory.
```bash
figlet-2.2.5-1.el9.x86_64.rpm
```
Create the GPG keys to sign the package and then list the keys
```bash
gpg --full-generate-key
gpg --list-keys
```
Configure rpmmacros file
```bash
echo '%_gpg_name KEYID' >> ~/.rpmmacros
```
Sign the package and verify the signature
```bash
rpm --addsign ~/rpmbuild/RPMS/x86_64/figlet-2.2.5-1.x86_64.rpm
rpm -Kv ~/rpmbuild/RPMS/x86_64/figlet-2.2.5-1.x86_64.rpm
```
Export the public and key to use.
```bash
gpg --list-keys
gpg --armor --export 1234ABCD5678EF9012345678ABCD1234EF901234 > ~/karan-public.asc
```
Export the private key
```bash
gpg --armor --export-secret-keys 1234ABCD5678EF9012345678ABCD1234EF901234 > ~/karan-private.asc
```
To import these keys on a different system run below commands.
```bash
gpg --import ~/karan-public.asc
gpg --import ~/karan-private.asc
```
Then list the keys on system where you imported it.
```bash
gpg --list-secret-keys
```
Configure the macros file.
```bash
echo '%_gpg_name karan' >> ~/.rpmmacros
```
Try signing the package. First install the rpm-sign package and sign the rpm
```bash
dnf install rpm-sign -y
rpm --addsign /path/to/package.rpm
```
Check sign on the package
```bash
rpm -Kv /path/to/package.rpm
```
