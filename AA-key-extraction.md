## AA key extraction

Most factory head units are built on Google's own receiver and only accept a phone whose
certificate comes from Google. If yours refuses AARE ("status -3" in the connection log, or the
car says the phone and vehicle disagree), give AARE Android Auto's certificate:

**The quick way:** under *Advanced > Phone certificates*, tap **Download certificate**. AARE
fetches the certificate and key extracted from the latest Android Auto app by
[iscle/android-auto-certificates](https://github.com/iscle/android-auto-certificates), checks that
the certificate is issued by Google Automotive Link and that the key matches it, and adds it
(replacing an earlier download). AARE also offers it by itself when a car refuses its own
certificate.

The certificate has an end date, shown there ("until …"), and head units refuse it after that
date. Turn on *Update the downloaded certificate automatically* to get the new one when it's
published; AARE warns two weeks before the expiry either way.

<details>
<summary><b>Extracting it yourself</b>, from an Android Auto APK</summary>

1. On your computer, clone this repository, or use **Code → Download ZIP** on GitHub and
   extract it. Open a terminal in the repository folder, where [extract_key.py](https://github.com/prototux/AARE/blob/main/extract_key.py)
   is located alongside this README. For Git:

   ```sh
   git clone https://github.com/prototux/AARE.git
   cd AARE
   ```

2. Download the APKm of Android Auto/com.google.android.projection.gearhead, for example from
   [APKPure](https://apkpure.com/fr/android-auto/com.google.android.projection.gearhead) or
   [APKMirror](https://www.apkmirror.com/apk/google-inc/android-auto/), and place it in the
   repository folder.

3. With Python 3 installed on your computer, run the script from that folder, replacing the
   filename with the name of your downloaded APKm:

   ```sh
   python3 extract_key.py com.google.android.projection.gearhead.apkm
   ```

4. The key and certificate are the `carservice_key.pem` and `carservice_cert.pem`. Copy them on
   your phone.

5. Open those two files with AARE. It should now work with the head unit.

If it prints `FAILED: no valid key derived`, check that you gave it the whole bundle or the base
APK: the split APKs hold no key. Run it again with `-v` to see the certificates and the salt and
key-blob candidates it finds in each dex. If there are none, the layout changed in that Android
Auto build (the docstring at the top of `extract_key.py` says what it looks for): open an issue
with the Android Auto version.

</details>

[docs/certificates.md](https://github.com/prototux/AARE/blob/main/docs/certificates.md) explains the certificates in detail: what Google's
Android Auto presents and requires, which head units check what, and how to read AARE's
connection log when a car doesn't connect.
