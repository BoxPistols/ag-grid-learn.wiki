# Basic Table

```tsx
import React, {
  useState,
  useRef,
  useEffect,
  useMemo,
  useCallback,
} from "react";
import { AgGridReact } from "ag-grid-react";
import "ag-grid-community/styles/ag-grid.css";
import "ag-grid-community/styles/ag-theme-alpine.css";
import { Button, Typography } from "@mui/material";

const AgTableBasic = () => {
  // GridのAPIにアクセスするためのRef
  const gridRef = useRef<AgGridReact>(null);

  // 表示するテーブルの行データ
  const [rowData, setRowData] = useState<any[]>([]);

  // 各カラムの定義
  const [columnDefs, setColumnDefs] = useState([
    { field: "make", filter: true }, // メーカー
    { field: "model", filter: true }, // 車種
    { field: "price" }, // 価格
  ]);

  // カラムの共通のプロパティを設定するオブジェクト
  const defaultColDef = useMemo(
    () => ({
      sortable: true,
      filter: true,
    }),
    []
  );

  // セルクリック時の処理
  const handleCellClicked = useCallback((e: any) => {
    console.log("cellClicked", e);
  }, []);

  // データの読み込み処理
  useEffect(() => {
    fetch("https://www.ag-grid.com/example-assets/row-data.json")
      .then((result) => result.json())
      .then((rowData) => setRowData(rowData));
  }, []);

  // Clear Selectの処理
  const handleButtonClicked = useCallback((_e: any) => {
    gridRef.current?.api.deselectAll();
  }, []);

  return (
    <div>
      <main className="main">
        <Typography variant="h2" color="initial">
          Basic Table
        </Typography>

        <div className="ag-theme-alpine" style={{ width: 500, height: 500 }}>
          <AgGridReact
            ref={gridRef}
            rowData={rowData}
            columnDefs={columnDefs}
            defaultColDef={defaultColDef}
            animateRows={true}
            rowSelection="multiple"
            onCellClicked={handleCellClicked}
          />
        </div>
        <Button variant="outlined" sx={{ mt: 1 }} onClick={handleButtonClicked}>
          Clear Select
        </Button>
      </main>
    </div>
  );
};

export default AgTableBasic;
```


## 再 Basic Table
リファクタリング

改善要点：
- useMemo の使用に関する警告については、defaultColDef が依存関係を持たないために発生しています。defaultColDef は固定値であり、useMemo によるメモ化の恩恵を受ける必要がありません -> Memo化しない
- gridRef.current の初期値が undefined であり、AgGridReact コンポーネントの ref に割り当てることができない -> gridRef の初期値を null に設定し、AgGridReact コンポーネントの ref に割り当てることができるようにする必要があります。

概要：
- rowData や columnDefs などのステートを使用し、API リクエストやイベントハンドリングを行っています。また、useRef フックを使用して AgGridReact コンポントの参照を確立し、gridRef.current を使用して AgGridReact コンポーネントのメソッドを呼び出すことができます。
- useCallback フックを使用してイベントハンドラーを定義することで、性能の最適化を行っています
- <button> 要素を使ってボタンをクリックすると buttonListener 関数が呼ばれるようになっています。
  - buttonListener 関数は、gridRef.current が存在する場合に、gridRef.current.api.deselectAll() を呼び出して、AgGridReact コンポーネントの api プロパティを使用して全ての選択を解除する処理を行います。
- <div> 要素の中に className 属性を使って "ag-theme-alpine" という CSS クラスを適用し、スタイルを設定して AgGridReact コンポーネントを表示しています。
- AgGridReact コンポーネントには rowData、columnDefs、defaultColDef、animateRows、rowSelection、onCellClicked といったプロパティを渡して初期設定を行っています。

```tsx
import React, { useState, useRef, useEffect, useCallback } from "react";
import { AgGridReact } from "ag-grid-react";

import "ag-grid-community/styles/ag-grid.css";
import "ag-grid-community/styles/ag-theme-alpine.css";

const AgTableBasic = () => {
  // rowData ステートの初期値を設定
  const [rowData, setRowData] = useState();

  // columnDefs ステートの初期値を設定
  const [columnDefs, setColumnDefs] = useState([
    { field: "make", filter: true },
    { field: "model", filter: true },
    { field: "price" },
  ]);

  // セルクリックのイベントハンドラーを useCallback フックを使用して定義
  const cellClickedListener = useCallback((event: any) => {
    console.log("cellClicked", event);
  }, []);

  // API リクエストを行い、rowData ステートを更新する副作用を useEffect フックで定義
  useEffect(() => {
    fetch("https://www.ag-grid.com/example-assets/row-data.json")
      .then((result) => result.json())
      .then((rowData) => setRowData(rowData));
  }, []);

  // AgGridReact コンポーネントの参照を格納するための MutableRefObject を作成
  const gridRef: React.MutableRefObject<AgGridReact<any> | null> = useRef(null);

  // ボタンクリックのイベントハンドラーを useCallback フックを使用して定義
  const buttonListener = useCallback((_e: any) => {
    // gridRef.current が null でない場合に deselectAll メソッドを呼び出す
    if (gridRef.current) {
      gridRef.current.api.deselectAll();
    }
  }, []);

  return (
    <div>
      {/* ボタンクリック時に buttonListener 関数を呼び出すボタンを表示 */}
      <button onClick={buttonListener}>Push Me</button>
      {/* AgGridReact コンポーネントを表示 */}
      <div className="ag-theme-alpine" style={{ width: 500, height: 500 }}>
        <AgGridReact
          // gridRef を AgGridReact コンポーネントに渡し、参照を確立
          ref={gridRef}
          rowData={rowData}
          columnDefs={columnDefs}
          defaultColDef={{ sortable: true }}
          animateRows={true}
          rowSelection="multiple"
          // セルクリックのイベントハンドラーを設定
          onCellClicked={cellClickedListener}
        />
      </div>
    </div>
  );
};

export default AgTableBasic;

```