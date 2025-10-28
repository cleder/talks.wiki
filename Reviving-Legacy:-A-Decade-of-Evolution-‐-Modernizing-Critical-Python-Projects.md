
# Introduction:

### Briefly introduce your two critical Python projects.

I developed [FastKML](https://github.com/cleder/fastkml) to scratch my own itch. I needed to integrate maps in a website.
In 2012 [KML](https://developers.google.com/kml) was the de facto standard for visualizing geospatial information on the web.
[GeoJson](https://geojson.org/) was in its infancy and not yet supported out of the box by [OpenLayers](https://openlayers.org/), which was the best choice to embed maps in websites.
Several other packages existed, but they were either too limited in their scope, no python 3 support, or their performance was not as good as I needed. Performance was a driver so I used lxml instead of the XML DOM which some of the contemporary kml libraries used.

### Highlight their age and the technical debt that has accumulated over the years.

The first iteration depended on [shapely](https://github.com/shapely/shapely), which is a great project but depended on C libraries which made it a little more challenging to install. That was the birth of [pygeoif](https://github.com/cleder/pygeoif), an implementation of basic geospatial objects in pure python with no dependencies outside the standard library. pygeoif was meant as a drop-in sub set replacement for shapely in pure python, when you needed geospatial objects but not all the features shapely provided. The API was aligned to shapely so that you could migrate from pygeoif with just replacing `from pygeoif import ...` with `from shapely import ...` 

### Emphasize the importance of keeping legacy projects up to date and the impact on maintainability and performance.

Fast forward to 2020. 
GeoJson has replaced KML as the best choice to display geospatial information on the web.

Since the early days of the project I moved on to other jobs which did not require any GIS. 
I was surprised when I checked the downloads how popular the packages still were.
When Job hunting people still looked at my packages.
They now looked dated without type annotations and some workarounds for python 2 compatibility.
The code was almost a decade old, I learned a lot in the meantime, and it was written in a way, that if I had to code review it today it would have never passed.

On the upside it had a good 95+% test coverage and over the years relatively few bugs were reported.
It still worked as intended and solved some specific problems.

## Section 1: Recognizing the Need for Change

### Discuss the factors that led to the decision to modernize and refactor the projects.

No nice `__repr__` ambiguous function signatures.


### Highlight the challenges and issues that had become evident.

Hard to change and to add new features.
The logic was convoluted, code duplication, implementing new features resulted in shotgun surgery requiring changes all over the codebase.

The shapely API had drifted gently fully embracing the PEP8 style

### Explain how evolving technology and user needs influenced the decision.

A main driver was the introduction of type hints to python, which I think has improved code maintainability and clarity.


The last 0.7 version of pygeoif was released in 2017, and the first beta of the 1.0 series was released in Sept 2021, almost exactly one year later in 2022 1.0 was released as stable. Fully type annotated and type checked with mypy.
Advanced testing techniques such as property based testing with hypothesis and mutation testing with mutmut improved the code quality and reliability.

Since then it has matured to version 1.5 released Oct 2025

After a long period of inactivity (version 0.11 was released in 2015) FastKML 0.12 was released in September 2021 incorporating long neglected PRs and minor improvements.
One month later, 1.0 alpha 1 was released on pypi.
I would not have imagined back then how long it would take to make my vision of the final product come true.
It took 18 iterations (18 prereleases on PyPI) from 2021 to 2024 until in November 2024 I was finally satisfied with the result and called it 1.0.

## Section 2: Planning and Strategy

### Describe the planning process, including defining project goals, objectives, and success criteria.
### Explain how you prioritized which parts of the project to refactor.
### Discuss the technology stack, libraries, and tools chosen for the modernization.

## Section 3: Codebase Analysis and Cleanup

### Share the methods and tools you used to assess the existing codebase.

Mypy turned out to be very useful, guiding the process and flagging up issues early.
Also refactor and extend the tests.

### Discuss the process of identifying and addressing technical debt.
### Highlight specific code areas or patterns that required the most attention.

## Section 4: Refactoring and Improvements

[Sandy Metz: All the little things](https://www.youtube.com/watch?v=x1wnI0AxpEU).

### Detail the specific refactoring techniques and practices used.
### Explain how you improved code readability, maintainability, and performance.
### Share any notable success stories or challenges faced during the refactoring process.

False starts and premature optimizations.
Merge now or merge never.


## Section 5: Testing and Quality Assurance

### Describe the testing strategies and methodologies employed.
### Explain how you ensured that the modernized code retained its integrity.
### Share insights into regression testing and maintaining backward compatibility.

## Section 6: Adoption of Best Practices

### Discuss the adoption of modern best practices in Python development.
### Mention the use of documentation, code reviews, and version control.
### Emphasize how this helped improve project sustainability.

## Section 7: Deployment and User Impact

### Explain the process of deploying the modernized code into production.
### Share feedback and impact from end-users and stakeholders.
### Highlight any performance improvements or user experience enhancements.

## Section 8: Ongoing Maintenance and Future Considerations

### Discuss the importance of continuous maintenance and updates.
### Share insights into your strategies for ongoing support.
### Mention future considerations such as scaling, feature development, and staying current with Python advancements.

# Conclusion:

### Summarize the key takeaways from the modernization process.
### Reflect on the impact of the refactoring work on your projects.
## Encourage other developers to consider modernizing their legacy projects.
#Call to Action:

### Invite readers to share their experiences with refactoring legacy code.
### Provide links to your two Python projects and any relevant resources or documentation.
### Encourage feedback, questions, and discussions in the comments section.
#Author Bio:

### Share a brief author bio, including your experience and expertise in Python development.
# References and Acknowledgments:

### Acknowledge any tools, libraries, or resources that were instrumental in the modernization process.
### Conclusion and Post Publication:

### Thank readers for their time and interest.
### Share the publication date and promote the blog post through your social media and professional networks.
