{% if bestelling.menuitem.subgerecht.gerecht == 2 }}
{{ niffo }} 
{% endif %}

$invoice = $this->getDoctrine()->getRepository(MenuItem::class)->findAll();
