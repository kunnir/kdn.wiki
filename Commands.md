```sh
npm unlink -g kdn-cli

mkdir kdn-cli
cd kdn-cli
npm init -y
npm install commander fs-extra chalk
npm install -D typescript @types/node @types/fs-extra
npx tsc --init

edit package.json
edit tsconfig.json 

npm run build
npm link
kdn --version
```