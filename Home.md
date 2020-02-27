`import { Component,Renderer2, ViewChild, OnInit, ElementRef } from '@angular/core';
import { SpinnService } from '../../core/services/spin.service';
import { Configurations } from '../../shared/models/configurations.model';
import { Spin } from '../../shared/models/spin.module';
import { ResultStatList } from '../../shared/models/resultstatList.model';
import { HttpClient } from '@angular/common/http';
import { NgxSpinnerService } from "ngx-spinner";

@Component({
  selector: 'app-roulette',
  templateUrl: './roulette.component.html',
  styleUrls: ['./roulette.component.css']
})
`