Amazon Lambda ist ein Dienst der Rechenroutinnen innerhalb der Cloud ausführt. Wir nutzen den Dienst um die Auswertung für den Patienten innerhalb von der Connect Instanz zu berechnen.

### Amazon Lambda einrichten

Um Amazon Lambda einzurichten gehen wir genauso vor wie bei der Connect Instanz. Wir loggen uns in die Amazon Web Services ein und geben Lambda in die Suchfunktion ein. Anschließend folgt wieder ein geführter Leitfaden

- Region auswählen -> Frankfurt 
- Create function

Der Link zur Lambdafunktion, wird später beim Export des Fragebogens wichtig. Sie können Ihn entweder Zwischenspeichern oder hier her später zurück kehren.

### Lamdafunktion anlegen und Import aus Template

Um eine neue Funktion anzulegen klicken Sie auf neue Funktion

- Funktionsname: determineWordsForApp
- Laufzeit: Node.js  
- Funktion erstellen drücken

index.js: 
```javascript
var http = require('http');
var fn = require('./evaluate');

exports.handler = function (event, context, callback) {

    var data = JSON.stringify(event);
    var patientData = JSON.parse(data);

    var { scoreMap, ...answers } = patientData.Details.ContactData.Attributes;
    var phoneNumber = patientData.Details.ContactData.CustomerEndpoint.Address;
    var serviceNumber = patientData.Details.ContactData.SystemEndpoint.Address;
    var languageCode = phoneNumber.startsWith("+49") ? "de" : "en";


    var xmlPayload = fn.generateXMLPayload(answers, languageCode);
    var recommendationTerm = fn.answersToStatements(answers, scoreMap);
    
    var payload = xmlPayload;

    var post_options = {
        host: 'api.cov2words.com', // TODO
        path: '/api/pair/create', // TODO
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Content-Length': Buffer.byteLength(JSON.stringify(payload)),
            'Authorization': 'Basic Y292MndvcmRzOmNvdjJ0ZXN0'
        }
    };


    var post_req = http.request(post_options, function (res) {
        res.setEncoding('utf8');
        res.on('data', function (chunk) {

            var responseObject = JSON.parse(chunk);

            var data = responseObject.data;
            var words = data.words;

            var word1 = serviceNumber.startsWith("+1") ? JSON.parse(JSON.stringify(words.filter(function (element) { return element.order == 0; })))[0].word : JSON.parse(JSON.stringify(words.filter(function (element) { return element.order == 0; })))[0].word;
            var word2 = serviceNumber.startsWith("+1") ? JSON.parse(JSON.stringify(words.filter(function (element) { return element.order == 1; })))[0].word : JSON.parse(JSON.stringify(words.filter(function (element) { return element.order == 1; })))[0].word;
            var recommendation = recommendationTerm
            var resultMap = {
                recommendation: recommendation,
                word1: word1,
                word2: word2
            }
            callback(null, resultMap);

            context.succeed();
        });
        res.on('error', function (e) {
            console.log("Got error: " + e.message);
            context.done(null, 'FAILURE');
        });

    });


    console.log('post_req' + JSON.stringify(post_req));

    // post the data
    post_req.write(JSON.stringify(payload));//TODO post_data
    post_req.end();
}

```
![NotLikeThisEmote](https://emoji.gg/assets/emoji/5960_NotLikeThis.png "Not like this!")

evaluate.js:
```javascript
const generateXMLPayload = (answers, languageCode) => {
  // headsup: answer keys have to follow a specific pattern
  // there is no error handling yet. slice might be unneccesary.
  // TODO: declare allowed pattern for keys.
  // TODO: order of recommendations?
  const xmlTagList = Object.keys(answers).map(a => {
    return `<${a}>${answers[a]}</${a}>`
  })
  console.log(JSON.stringify(xmlTagList));
  const xmlTags = xmlTagList.join("")
  const answersXML = `<PATIENT>${xmlTags}</PATIENT>`
  return {"answer": answersXML, "language": languageCode}
}

const evalCondtion = (value, operand, targetValue) => {

    switch (operand) {
      case "==":
        return value === targetValue
      case "!=":
        return value !== targetValue
      case "<=":
        return value <= targetValue
      case ">=":
        return value >= targetValue
      case "&&":
        return value && targetValue
      case "||":
        return value || targetValue
      default:
        console.log("FAIL RAISE ERROR")
        return undefined
    }
  }

  const getEvaluations = (statements, conditions, answers) => {

    /*  evaluate each statement's conditions with the answers given. return array of strings */

    let evaluations = []

    statements.forEach(statement => {

      let truthList = []

      statement.conditions.forEach((conditionUUID, i) => {
        let condition = conditions.find(cond => cond.uuid === conditionUUID)
        let conditionTruthList = []
        let conditionTrue

        /* statement conditions can be chained together. if theres is a follow-up condition, current condition will have combination property */

        if (condition.hasOwnProperty("combination")) {

          let nextconditionUUID = statement.conditions[i+1]
          let nextcondition = conditions.find(cond => cond.uuid === nextconditionUUID)
          let nextcondtionTruthList = []

          nextcondition.selected.forEach(sel => {
            let answer = answers[sel]
            let { operand, value} = nextcondition
            let {val, offset} = value
            answer = parseInt(answer)// - 1
            val = parseInt(val) + parseInt(offset)
            let nextconditionTrue = evalCondtion(answer, operand, val)
            //console.log(`${answer} ${operand} ${val} is ${nextconditionTrue}`)
            nextcondtionTruthList.push(nextconditionTrue)
          })

          condition.selected.forEach(sel => {
            let answer = answers[sel]
            let { operand, value} = condition
            let {val, offset} = value
            answer = parseInt(answer)// - 1
            val = parseInt(val) + parseInt(offset)
            let conditionTrue = evalCondtion(answer, operand, val)
            //console.log(`${answer} ${operand} ${val} is ${conditionTrue}`)
            conditionTruthList.push(conditionTrue)
          })

          let cListTrue = conditionTruthList.every(c => c === true)
          let nListTrue = nextcondtionTruthList.every(c => c === true)

          conditionTrue = evalCondtion(
            cListTrue, condition.combination, nListTrue
          )
        }

        else {

          condition.selected.forEach(sel => {
            let answer = answers[sel]
            let { operand, value} = condition
            let {val, offset} = value
            answer = parseInt(answer)// -1
            val = parseInt(val) + parseInt(offset)
            let conditionTrue = evalCondtion(answer, operand, val)
            //console.log(`${answer} ${operand} ${val} is ${conditionTrue}`)
            conditionTruthList.push(conditionTrue)
          })

          conditionTrue = conditionTruthList.every(c => c === true)
        }

        if (i + 1 !== statement.conditions.length || i === 0) {
          truthList.push(conditionTrue)
        }

      })

      truthList.every(t => t === true) ? evaluations.push(statement.trueText) : evaluations.push(statement.falseText)

    })

    console.log(JSON.stringify(evaluations))

    return evaluations
  }

const answersToStatements = (answers, scoreMap) => {

  const { conditions, statements } = JSON.parse(scoreMap);

  let s = Object.keys(statements).map(x => statements[x]),
      c = Object.keys(conditions).map(x => conditions[x])
  
  return getEvaluations(s, c, answers).join('')
};

const functions = {
  generateXMLPayload, answersToStatements
};

module.exports = functions;

```