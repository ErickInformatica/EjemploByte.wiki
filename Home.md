Welcome to the EjemploByte wiki!

# Modelo Almacenadora
```typescript
export class Almacenadoras{
    constructor(
        public code:number,
        public codigo:number,
        public descripcion: string,
        public description: string,
        public empresa: string,
        public error: boolean
    ){}
}
```

# Servicio Almacenadora
```typescript
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs/';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Almacenadoras } from '../models/almacenadoras.model';



@Injectable()
export class AlmacenadorasService {

  constructor(public _http: HttpClient) { }


  listAlmacenadoras(): Observable<any>{
    let headers = new HttpHeaders().set('Content-Type', 'application/json');

    return this._http.get('http://13.58.152.114:5000/v1/almacenadora/list?empresa=1',{headers: headers});
  }


}

```