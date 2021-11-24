## どんなフレームワーク？
Testing LibraryにReact DOMが対応したテストフレームワーク  
Testing LibraryはVueとかAngularにも対応するらしいのでつぶしが利きそう...

## インストール
```
npm install --save-dev @testing-library/react
```
react-create-appでプロジェクトを開始した場合はインストールされている模様  

## render
```
const {queryByLabelText, getByLabelText} = render(
    <CheckboxWithLabel labelOn="On" labelOff="Off" />,
  );
```
コンポーネントやページ(React DOM)をrenderする。  
renderメソッドはDOM要素を取得するQueryやGet系のメソッド、containerオブジェクトを任意に返すことができる。

## example 
```
import userEvent from '@testing-library/user-event';
import ToDoView from '../components/ToDoView'

test('can add a new todo' () => {
  const { getByText, getByLabelText } = render(<ToDoView />);
  const inputField = getByLabelText('ToDo追加:');
  const submitButton = getByText('送信');
  userEvent(inputField).type('定例ミーティング');
  userEvent(submitButton).click(submitButton);
  expect(getByText('定例ミーティング')).toBeDefined();
});
```
* 手順
1. renderでDOMを生成
2. getBy...でDOMを取得  
3. userEventでクリックや入力処理
4. expect()で検証 <- ここはJestの処理


## container  
ReactDOM.renderによる処理と同じDOM要素が返される。  
querySelectorなどで子要素のDOMを取得してテストが可能  

## 参考文献
* [React Testing Libraryの使い方](https://qiita.com/ossan-engineer/items/4757d7457fafd44d2d2f)  
* [ReactComponentのテストについてまとめ](https://qiita.com/putan/items/c43afc15cbdccd28075f)　　
* [API |Testing Library](https://testing-library.com/docs/react-testing-library/api/#container-1)
* [Enzyme vs React Testing Library結局どっちがいいのか問題に対する個人的な回答](https://qiita.com/nnishimura/items/521af77125d2b7ad49c5)
* [Testing React Apps](https://jestjs.io/docs/tutorial-react)　　
* [About Queries](https://testing-library.com/docs/queries/about#types-of-queries)  
* [Reactアプリをテスト](https://jestjs.io/ja/docs/tutorial-react)  
* [React Testing Libraryの使い方](https://blog.engineer.adways.net/entry/2020/06/12/150000)  
* [create-react-appでreact-testing-libraryを使ってテストする](https://dev-yakuza.posstree.com/react/create-react-app/react-testing-library/#%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%82%A2%E3%83%97%E3%83%AA%E9%96%8B%E7%99%BA)  