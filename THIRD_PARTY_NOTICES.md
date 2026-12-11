# Third-Party Notices

English Pronunciation Lab

本アプリケーションは、以下の第三者が開発したオープンソースソフトウェア、音声認識モデルおよび発音辞書を利用しています。

## 1. OpenPronounce

- Project: OpenPronounce
- Copyright: OpenPronounce contributors
- License: GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)
- Website: https://openpronounce.github.io/
- Source code: https://github.com/OpenPronounce/openpronounce.github.io
- Licensing information: https://openpronounce.github.io/docs/licensing.html
- License text: https://www.gnu.org/licenses/agpl-3.0.txt

本アプリケーションでは、OpenPronounceのブラウザ向け発音評価エンジンを利用しています。評価エンジン本体は改変せず、独自の学習用インターフェースから呼び出しています。

## 2. Wav2Vec2 English Phoneme Recognition Model

- Model: OpenPronounce/wav2vec2-base-phones-en
- License: AGPL-3.0
- Model card: https://huggingface.co/OpenPronounce/wav2vec2-base-phones-en
- Model file: onnx/model_int8.onnx

本アプリケーションでは、英語の音素認識および発音評価のために、このモデルを使用しています。モデル自体の改変は行っていません。

## 3. ONNX Runtime Web

- Version: 1.22.0
- Source code: https://github.com/microsoft/onnxruntime
- License: MIT License

Copyright (c) Microsoft Corporation

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 4. CMU Pronouncing Dictionary

- Project: Carnegie Mellon University Pronouncing Dictionary
- Source code: https://github.com/cmusphinx/cmudict

Copyright (C) 1993-2015 Carnegie Mellon University. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.
   The contents of this file are deemed to be source code.

2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in
   the documentation and/or other materials provided with the
   distribution.

This work was supported in part by funding from the Defense Advanced
Research Projects Agency, the Office of Naval Research and the National
Science Foundation of the United States of America, and by member
companies of the Carnegie Mellon Sphinx Speech Consortium. We acknowledge
the contributions of many volunteers to the expansion and improvement of
this dictionary.

THIS SOFTWARE IS PROVIDED BY CARNEGIE MELLON UNIVERSITY ``AS IS'' AND
ANY EXPRESSED OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO,
THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR
PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL CARNEGIE MELLON UNIVERSITY
NOR ITS EMPLOYEES BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## 5. Browser Speech Synthesis

模範音声の再生には、Web Speech APIを通じて、利用者のOSまたはブラウザが提供する音声合成機能を使用しています。

音声合成モデルそのものを本アプリケーションに同梱したり、再配布したりすることはありません。各音声サービスには、それぞれの提供元の利用条件が適用されます。

## 6. Disclaimer

English Pronunciation Labは独立した教育用アプリケーションであり、上記の開発元による公式製品ではありません。

第三者のソフトウェアおよびモデルに関する権利は、それぞれの権利者に帰属します。

Last updated: 2026-12-11

## 7. Additional Third-Party License Information

### OpenPronounce

- https://openpronounce.github.io/docs/licensing.html
- https://github.com/OpenPronounce/OpenPronounce

### ONNX Runtime Web 1.22.0

- https://github.com/microsoft/onnxruntime/tree/v1.22.0
- https://github.com/microsoft/onnxruntime/blob/v1.22.0/LICENSE
- https://github.com/microsoft/onnxruntime/blob/v1.22.0/ThirdPartyNotices.txt

Third-party components remain subject to their
respective copyright notices and license terms.
