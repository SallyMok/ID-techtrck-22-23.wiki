## D3

Om de scatterplot grafiek te maken, heb ik D3 hiervoor gebruikt. In de grafiek heb ik een tooltip gebruik, wanneer de gebruiker over een cirkel hovert dat er dan metadata van de anime tevoorschijn komt. Eerst zou ik met mijn concept de top 10 meest bekeken anime tonen, maar in Myanimelist worden de anime gerangschikt op meeste stemmen en niet meest bekeken. En in plaats van alleen 10 anime te laten zien, laat ik nu 25 zien, want anders wordt de grafiek erg klein.
<img width="1416" alt="Schermafbeelding 2023-02-02 om 09 51 52" src="https://user-images.githubusercontent.com/90249080/216300397-f1b21b35-cfe1-41ec-a126-05fb62b9daa2.png">


## Code van D3 en functies


```
let xScale
let yScale

let width = 800
let height = 500
let padding= 40



let svg = d3.select("svg")
let tooltip = d3.select("#tooltip")



let drawCanvas = () => {
    svg.attr("width", width)
    svg.attr("height", height)
}



let generateScales = () => {
    xScale = d3.scaleLinear()
                .domain([d3.min(newArray, (item) => {
                    return item ["rank"]
                }) -.5, d3.max(newArray, (item) => {
                    return item ["rank"]
                }) +.5])
                .range([padding, width - padding])

    yScale = d3.scaleTime()
                .domain([d3.max(newArray, (item) => {
                    return item["year"]
                })+.5, d3.min(newArray, (item) => {
                    return item ["year"]
                }) -.5])
                .range([padding, height - padding])            
}


let drawPoints = () => {

    svg.selectAll("circle")
        .data(newArray)
        .enter()
        .append("circle")
        .attr("class", "dot")
        .attr("r", "13")
        .attr("data-xvalue", (item) => {
            return item["rank"]
        })
        .attr("data-yvalue", (item) => {
            return item["year"]
        })
        .attr("cx", (item) => {
            return xScale(item["rank"])
        })
        .attr("cy", (item) => {
            return yScale(item["year"])
        })
       .attr("fill", (item) => {
            if(item["episodes"] > 14) {
                return "orange"
            }else if(item["episodes"] == 13){
                return "green"
            }
            else {
                return "blue"
            }
       })
       .on("mouseover", (item) => {
            tooltip.transition()
                    .style("visibility", "visible")
            if(item["score"] < 8.80) {

                
                
            }
            else{
                
                tooltip.text("Title: " + item["title"]  + " | " + "Score: " + item["score"] + " | " + "Rank: " + item["rank"])
                    .attr("x", 10)
                const img = new Image(); 
                img.src = item["image"];
                document.getElementById('tooltip').appendChild(img);
               
                

                
            
               
        }
       })
       .on("mouseout", (item) => {
            tooltip.transition()
                    .style("visibility", "hidden")
            
                  
       })
        
}


let generateAxes = () => {
    
    let xAxis = d3.axisBottom(xScale)
                    .tickFormat(d3.format("d"))
                    

    let yAxis = d3.axisLeft(yScale)
                    .tickFormat(d3.format("d"))
    
    svg.append("g")
        .call(xAxis.ticks(20))
        .attr("id", "x-axis")
        .attr("transform", "translate(0, " + (height - padding) + ")")
        .selectAll("text")
        .style("font-size", "14px")
        .style("font-weight", "bold")
        
    

    svg.append("g")
        .call(yAxis.ticks(25))
        .attr("id", "y-axis")
        .attr("transform", "translate(" + padding + " , 0)")
        .selectAll("text")
        .style("font-size", "14px")
        .style("font-weight", "bold")




}


drawCanvas();
generateScales();
drawPoints();
generateAxes()


});
```
