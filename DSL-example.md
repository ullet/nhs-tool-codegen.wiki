The content for a myth buster is defined using a simple internal (Ruby) DSL similar to the following.

    title 'Alcohol myth buster'

    introduction do
      text <<-eos
        There are so many stories around alcohol and drinking that it’s
        hard to know what to believe. Being informed about the facts is
        the best way to make sure that you drink safely.
      eos

      image 'images/myth-buster/alcohol/intro.jpg'

      start_button_text 'Do you know the facts?'
    end

    more_information do
      text <<-eos
        For further information about alchol-related issues try the
        following:
      eos

      link {
        text 'Take the alcohol self-assessment test'
        url 'http://www.nhs.uk/Tools/Pages/Alcoholcalculator.aspx' }

      link {
        text 'Download the drinks tracker'
        url 'http://www.nhs.uk/Tools/Pages/iphonedrinks.aspx' }

      // ... more links ...
    end

    question do
      statement <<-eos
        Women are affected by alcohol to the same degree as men.
      eos

      answer false

      explanation <<-eos
        Men have a higher average total body water content than women
        (62% compared to 52%), meaning men are better able to dilute
        alcohol than women. Other factors have also been reported that can
        make women more sensitive to alcohol, such as enzyme differences.
        All these factors mean that women are more at risk than men from
        the same level of drinking.
      eos
    end

    question do
      statement <<-eos
        Drinking water can lesson the effects of a hangover.
      eos

      answer true

      explanation <<-eos
        While food and water may ease some of the symptoms, they won't cure
        a hangover. The best way to avoid one is to moderate your drinking
        and have water between alcoholic drinks. Remember that water won't
        make you any less drunk or protect your liver.
      eos
    end

    // ... and more questions.

The elements of Ruby can be seen in the "do..end"s, the occasional use of curly brackets, and the heredocs (the <<-eos ... eos bits), and indeed, also in the case of the comments (// ... more links ..., etc.) which are valid Ruby syntax, and a potentially useful way to annotate the definition for whatever reason.