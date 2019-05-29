# ACLARO LA PARTE DEL HTML ESTA HECHO CON CLARITY VA A VARIAR EL MODAL Y LA TABLA DEPENDIENDO DEL FRAMEWORK QUE ESTEN UTILIZANDO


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

 readAlmacenadora(codigo: number): Observable<any>{
    let headers = new HttpHeaders().set('Content-Type', 'application/json');

    return this._http.get(`http://13.58.152.114:5000/v1/almacenadora/read?empresa=1&codigo=${codigo}`,{headers: headers});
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
  
  public status;
  public basic: boolean = false; //Esta variable es para abrir el modal en CLARITY no es necesaria dependiendo del framework de diseño

  //Variables Almacenadora
  public almacenadoras: Almacenadoras;
  public visualizarAlmacenadora: Almacenadoras;

  constructor(public _almacenadorasService: AlmacenadorasService) { 
      this.visualizarAlmacenadora = new Almacenadoras(0,0,"","","",true)
  }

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

readAlmacenadora(codigo){
    this._almacenadorasService.readAlmacenadora(codigo).subscribe(
      response=>{
        console.log(response)
        this.visualizarAlmacenadora = response;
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
          <td><button class="btn btn-outline" (click)="readAlmacenadora(alm.codigo); basic = true">Visualizar</button></td>
      </tr>
  </tbody>
</table>

<!-- Este modal es hecho en CLARITY puede variar dependiendo su framework -->
 <clr-modal [(clrModalOpen)]="basic" >
    <h3 class="modal-title">I have a nice title</h3>
    <div class="modal-body" >
        
      <form clrForm #formVisualizarAlmacen="ngForm">
        <clr-input-container>
            <label>Codigo</label>
            <input clrInput type="text" #codigo="ngModel" name="codigo" [(ngModel)]="visualizarAlmacenadora.codigo" />
        </clr-input-container>
        <clr-input-container>
            <label>Descripcion</label>
            <input clrInput type="text" #descripcion="ngModel" name="descripcion" [(ngModel)]="visualizarAlmacenadora.descripcion" />
        </clr-input-container>
        <clr-input-container>
          <label>Empresa</label>
          <input clrInput type="text" #empresa="ngModel" name="empresa" [(ngModel)]="visualizarAlmacenadora.empresa" />
      </clr-input-container>
      <button type="submit" class="btn btn-primary">Ok</button>
    </form>                   
  
    </div>
    <div class="modal-footer">
        <button type="button" class="btn btn-outline" >Cancel</button>
        <button type="button" class="btn btn-primary" (click)="basic = false">Ok</button>
    </div>
  </clr-modal>
```