https://ourcodeworld.com/articles/read/799/how-to-create-a-pdf-from-html-in-symfony-4-using-dompdf

$html = $this->renderView('default/mypdf.html.twig', [
            'menuItem ' =>  $this->getDoctrine()->getRepository(MenuItem::class)->findBy(['gerechtCode' => 2])
        ]);

<a href="{{ path('default') }}></a>

via ba