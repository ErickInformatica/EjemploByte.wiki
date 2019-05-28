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

# Componente Almacendora
### component.ts
```typescript
import { Component, OnInit } from '@angular/core';
import { AlmacenadorasService } from '../../services/almacenadoras.service';
import { Almacenadoras } from '../../models/almacenadoras.model';



@Component({
  selector: 'app-home',
  templateUrl: './almacenadora.component.html',
  styleUrls: ['./almacenadora.component.scss'],
  providers: [AlmacenadorasService]
})
export class AlmacenadoraComponent implements OnInit {
  public almacenadoras: Almacenadoras;
  public status;

  constructor(public _almacenadorasService: AlmacenadorasService) { }

  ngOnInit() {
    this.listarAlmacenadoras()
  }

 listarAlmacenadoras(){
    this._almacenadorasService.listAlmacenadoras().subscribe(
      response=>{
        console.log(response)
        this.almacenadoras = response;
      }
    )
  }

}
```
### component.html
```html
<table class="table">
  <thead>
      <tr>
          <th>codigo</th>
          <th>descripcion</th>
      </tr>
  </thead>
  <tbody>
      <tr *ngFor="let alm of almacenadoras">
          <td>{{ alm.codigo }}</td>   
          <td>{{ alm.descripcion }}</td>     
      </tr>
  </tbody>
</table>
```