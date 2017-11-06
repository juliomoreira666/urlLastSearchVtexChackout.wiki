`function alternatUrlAdd() {`
`var AddMore = Cookies.get("urlLastSearch");`
`document.getElementById('cart-choose-more-products').href = AddMore;`
`}`


`$(document).ready(function() {`
    `alternatUrlAdd();`
`});`