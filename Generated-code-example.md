The [[myth buster definition|DSL example]] is used to generate HTML markup ("the code") that is essentially the entire myth buster albeit without any nice interactive navigation (that is provided by the non-generated JavaScript).

    <div class="myth-buster">
      <div class="meta">
        <span class="title">Alcohol myth buster</span>
      </div>
      <div class="more-info">
        <h3>Alcohol myth buster</h3>
        <input class="back" type="button" value="&lt;&lt;" title="Back" />
        <p>For further information about alchol-related issues try the
    following:</p>
        <ul>
          <li><a href="http://www.nhs.uk/Tools/Pages/Alcoholcalculator.aspx">Take the alcohol self-assessment test</a></li>
          <li><a href="http://www.nhs.uk/Tools/Pages/iphonedrinks.aspx">Download the drinks tracker</a></li>
        </ul>
        <!-- other links omitted for succinctness -->
      </div>
      <div class="intro">
        <h3>Alcohol myth buster</h3>
        <input class="more-info" type="button" value="( i )" title="More information" />
        <p>There are so many stories around alcohol and drinking that it’s
    hard to know what to believe. Being informed about the facts is
    the best way to make sure that you drink safely.</p>
        <p><img src="images/myth-buster/alcohol/intro.jpg" alt="alt text" /></p>
        <p><input class="start" type="button" value="Do you know the facts?" /></p>
      </div>
      <div class="questions">
        <div class="question">
          <h3>Alcohol myth buster</h3>
          <input class="more-info" type="button" value="( i )" title="More information" />
          <div class="text">
            <p>"Women are affected by alcohol to the same degree as men."</p>
            <p class="counter">Myth 1/12</p>
          </div>
          <p>
            <input class="previous" type="button" value="&lt;&lt;"
             disabled="disabled" />
            <input class="true" type="button" value="True" />
            <input class="false correct" type="button" value="False" />
            <input class="next" type="button" value="&gt;&gt;"
             title="Skip to the next question"  />
          </p>
        </div>
        <div class="explanation">
          <h3>Alcohol myth buster</h3>
          <input class="more-info" type="button" value="( i )" title="More information" />
          <div class="text">
            <h4>The truth is...</h4>
            <p>Men have a higher average total body water content than women
    (62% compared to 52%), meaning men are better able to dilute
    alcohol than women. Other factors have also been reported that can
    make women more sensitive to alcohol, such as enzyme differences.
    All these factors mean that women are more at risk than men from
    the same level of drinking.</p>
            <p class="counter">Myth 1/12</p>
          </div>
          <p>
            <input class="previous" type="button" value="&lt;&lt;"
             disabled="disabled" />
            <input disabled="disabled" type="button" value="True" />
            <input disabled="disabled" type="button" value="False" />
            <input class="next" type="button" value="&gt;&gt;"
             title="Go to the next question"  />
          </p>
        </div>
        <div class="question">
          <h3>Alcohol myth buster</h3>
          <input class="more-info" type="button" value="( i )" title="More information" />
          <div class="text">
            <p>"Drinking water can lesson the effects of a hangover."</p>
            <p class="counter">Myth 2/12</p>
          </div>
          <p>
            <input class="previous" type="button" value="&lt;&lt;"
             title="Back to the previous question"  />
            <input class="true correct" type="button" value="True" />
            <input class="false" type="button" value="False" />
            <input class="next" type="button" value="&gt;&gt;"
             title="Skip to the next question"  />
          </p>
        </div>
        <div class="explanation">
          <h3>Alcohol myth buster</h3>
          <input class="more-info" type="button" value="( i )" title="More information" />
          <div class="text">
            <h4>The truth is...</h4>
            <p>While food and water may ease some of the symptoms, they won't cure
    a hangover. The best way to avoid one is to moderate your drinking
    and have water between alcoholic drinks. Remember that water won't
    make you any less drunk or protect your liver.</p>
            <p class="counter">Myth 2/12</p>
          </div>
          <p>
            <input class="previous" type="button" value="&lt;&lt;"
             title="Back to the previous question"  />
            <input disabled="disabled" type="button" value="True" />
            <input disabled="disabled" type="button" value="False" />
            <input class="next" type="button" value="&gt;&gt;"
             title="Go to the next question"  />
          </p>
        </div>
        <!-- other questions omitted for succinctness -->
      </div>
    </div>

If you [[view the generated HTML in a browser|Generated HTML rendered by browser]], the result is almost presentable as is, which is convenient for reviewing the generated content without having to navigate back and forth within the interactive tool.