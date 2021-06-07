nix-shell pyefun.nix 

```
with import <nixpkgs> {};

( let
    my_pyefun = python39.pkgs.buildPythonPackage rec {
      pname = "pyefun";
      version = "1.0.22.20210603.529";

      src = python39.pkgs.fetchPypi {
        inherit pname version;
        sha256 = "0zrpd1z2gg6sr004varj3pb256wfgn0pk07rvqrg2k7iv91h93m9";
      };

      doCheck = false;

      meta = {
        homepage = "https://gitee.com/duolabmeng666/pyefun";
        description = "pyefun 为python提供强大且易用的中文函数库，完整的封装了易语言核心支持库所有功能，以及易语言中简单易用的函数";
      };
    };

my_ubelt = python39.pkgs.buildPythonPackage rec {
      pname = "ubelt";
      version = "0.9.5";

      src = python39.pkgs.fetchPypi {
        inherit pname version;
        sha256 = "1ycj4xwh5h2a9jn6k0lv3cgx3a33apagw60vl4rqkd2gmsnw7jps";
      };

      doCheck = false;

      meta = {
        homepage = "https://github.com/Erotemic/ubelt";
        description = "A Python utility belt containing simple tools, a stdlib like feel, and extra batteries";
      };
    };

  in python39.withPackages (ps: [ps.wxPython_4_1 ps.chardet ps.pyperclip ps.pendulum ps.requests ps.python-dotenv
   my_ubelt my_pyefun])
).env


```