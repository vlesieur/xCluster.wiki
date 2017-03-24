# Ajouter l'option "exemple" au menu contextuel (clic droit)
* Ajouter le paramètre **exempleURL** dans : _app\index.html_
* Ajouter le paramètre **exemple** dans : _app\bower_components\angular-filemanager\src\js\providers\config.js_
* Implémenter la fonction **$scope.exemple** dans : _app\bower_components\angular-filemanager\src\js\controllers\main.js_
* Ajouter le squelette HTML suivant dans : _app\bower_components\angular-filemanager\src\templates\item-context-menu.html_

`		<li ng-show="config.allowedActions.exemple">
            <a href="" tabindex="-1" ng-click="modal('exemple')">
                <i class="glyphicon glyphicon-info-sign"></i> {{'exemple' | translate}}
            </a>
        </li>`
* Ajouter le squelette HTML suivant dans : _app\bower_components\angular-filemanager\src\templates\modals.html_

`<div class="modal animated fadeIn" id="exemple">`
  `<div class="modal-dialog">`
    `<div class="modal-content">`
		`<form ng-submit="exemple()">`
			`<div class="modal-header">`
				  `<button type="button" class="close" data-dismiss="modal">`
					  `<span aria-hidden="true">&times;</span>`
					  `<span class="sr-only">{{"close" | translate}}</span>`
				  `</button>`
				  `<h4 class="modal-title">exemple</h4>`
			`</div>`
			`<div class="modal-body">`
				`<!-- Write your specific inputs here -->`
			`</div>`
            `<div class="modal-footer">`
              `<button type="button" class="btn btn-default" data-dismiss="modal">{{"cancel" | translate}}</button>`
              `<button type="submit" class="btn btn-primary" ng-disabled="">{{'Ok' | translate}}</button>`
            `</div>`
		`</form>`
    `</div>`
  `</div>`
`</div>`
