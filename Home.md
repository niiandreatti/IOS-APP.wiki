
import UIKit

class ViewController: UIViewController {
    var valueArr = ["0"]
    var inputNum = 0.0
    var temp = 0.0
    var result = 0.0
    
    
    var pastState = ""
    var presentState = ""
    var beforeMultiState = ""
    
    @IBOutlet weak var currentValueLabel: UILabel!
    @IBOutlet weak var sumButton: UIButton!
    @IBOutlet weak var subButton: UIButton!
    
    override func viewDidLoad() {
        super.viewDidLoad()
       
        self.view.backgroundColor = UIColor(red: 0, green: 0.5, blue: 0.5, alpha: 0.5)
    }
    
    @IBAction func numberButton(_ sender: UIButton) {
        valueArr.append(sender.currentTitle!)
        inputNum = updateValue(valueArr)
        currentValueLabel.text = intOrDouble(inputNum)
        enableButtons(sumButton, subButton)
    }
    
    @IBAction func dotButton(_ sender: Any) {
        valueArr.append(".")
        inputNum = updateValue(valueArr)
        currentValueLabel.text = intOrDouble(inputNum)
        enableButtons(sumButton, subButton)
    }
    
    // Operator
    @IBAction func acButton(_ sender: Any) {
        pastState = ""
        presentState = ""
        beforeMultiState = ""
        temp = 0.0
        result = 0.0
        valueArr = del(valueArr)
        inputNum = updateValue(valueArr)
        currentValueLabel.text = intOrDouble(inputNum)
        enableButtons(sumButton, subButton)
    }
    
    @IBAction func pmButton(_ sender: Any) {
        inputNum = -inputNum
        currentValueLabel.text = intOrDouble(inputNum)
        enableButtons(sumButton, subButton)
    }
    
    @IBAction func percentButton(_ sender: Any) {
        inputNum = inputNum / 100
        currentValueLabel.text = intOrDouble(inputNum)
        enableButtons(sumButton, subButton)
    }
    
    @IBAction func sumButton(_ sender: UIButton) {

        pastState = presentState
        presentState = "sum"
        
        inputNum = Double(currentValueLabel.text ?? "0")!
        
        temp = calculateTwoNumbers(state: pastState, num1: temp, num2: inputNum)
        if pastState == "multi" || pastState == "div" {
            if beforeMultiState == "" {
                result = temp
            } else {
                result = calculateTwoNumbers(state: beforeMultiState, num1: result, num2: temp)
            }
        } else {
            result = calculateTwoNumbers(state: pastState, num1: result, num2: inputNum)
        }
        currentValueLabel.text = intOrDouble(result)
        valueArr = del(valueArr)
        sumButton.isUserInteractionEnabled = false
        beforeMultiState = "sum"
    }
    
    @IBAction func subButton(_ sender: UIButton) {
        pastState = presentState
        presentState = "sub"
        inputNum = Double(currentValueLabel.text ?? "0")!

        temp = calculateTwoNumbers(state: pastState, num1: temp, num2: inputNum)
        
        if pastState == "multi" || pastState == "div" {
            if beforeMultiState == "" {
                result = temp
            } else {
                result = calculateTwoNumbers(state: beforeMultiState, num1: result, num2: temp)
            }
        } else {        // sum or sub
            result = calculateTwoNumbers(state: pastState, num1: result, num2: inputNum)
        }
        
        currentValueLabel.text = intOrDouble(result)
        valueArr = del(valueArr)
        subButton.isUserInteractionEnabled = false
        beforeMultiState = "sub"
    }
    
    @IBAction func multiButton(_ sender: UIButton) {
        pastState = presentState
        presentState = "multi"
        inputNum = Double(currentValueLabel.text ?? "0")!
        

        if pastState == "multi" || pastState == "div" {
            temp = calculateTwoNumbers(state: pastState, num1: temp, num2: inputNum)
        } else
        {
            temp = inputNum
        }
        
        
        currentValueLabel.text = intOrDouble(temp)
        valueArr = del(valueArr)
        subButton.isUserInteractionEnabled = false
    }
    
    @IBAction func divButton(_ sender: UIButton) {
        pastState = presentState
        presentState = "div"
        inputNum = Double(currentValueLabel.text ?? "0")!
        
        if pastState == "multi" || pastState == "div" {
            temp = calculateTwoNumbers(state: pastState, num1: temp, num2: inputNum)
        } else
        {
            temp = inputNum
        }
        currentValueLabel.text = intOrDouble(temp)
        valueArr = del(valueArr)
        subButton.isUserInteractionEnabled = false
    }
    
    @IBAction func equalButton(_ sender: Any) {
        temp = calculateTwoNumbers(state: presentState, num1: temp, num2: inputNum)
        
        if pastState == "" {
            currentValueLabel.text = intOrDouble(temp)
        } else {
            if presentState == "multi" || presentState == "div" {
                if beforeMultiState == "" {
                    result = temp
                } else {
                    result = calculateTwoNumbers(state: beforeMultiState, num1: result, num2: temp)
                }
            } else {
                result = calculateTwoNumbers(state: presentState, num1: result, num2: inputNum)
            }
            currentValueLabel.text = intOrDouble(result)
        }
        pastState = ""
        presentState = ""
        beforeMultiState = ""
        temp = 0.0
        result = 0.0
        valueArr = del(valueArr)
        inputNum = updateValue(valueArr)
    }
}


func calculateTwoNumbers(state: String, num1: Double, num2: Double) -> Double {
    var result = 0.0
    
    switch state {
    case "sum":
        result = num1 + num2
    case "sub":
        result = num1 - num2
    case "multi":
        result = num1 * num2
    case "div":
        result = num1 / num2
    default:
        result = num2
    }
    return result
}


func intOrDouble(_ value: Double) -> String {
    let roundedValue = round(value * 1000000000) / 1000000000   // trouble shooting
    if roundedValue - Double(Int(roundedValue)) == 0 {
        return String(Int(roundedValue))
    } else {
        return String(roundedValue)
    }
}


func updateValue(_ arr: [String]) -> Double {
    let arrayToString = arr.map{String($0)}.joined()
    return Double(arrayToString) ?? 0.0
}


func del(_ arr: [String]) -> [String] {
    var result = [String]()
    result.append("0")
    return result
}

func enableButtons(_ button1: UIButton!, _ button2: UIButton!) {
    button1.isUserInteractionEnabled = true
    button2.isUserInteractionEnabled = true
}

