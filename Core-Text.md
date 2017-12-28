# Extract Text Size 

### Example Code 1
```swift 
extension UIFont {
    func sizeOfString (string: String, constrainedToWidth width: Double) -> CGSize {
        return NSString(string: string).boundingRectWithSize(CGSize(width: width, height: DBL_MAX),
            options: NSStringDrawingOptions.UsesLineFragmentOrigin,
            attributes: [NSFontAttributeName: self],
            context: nil).size
    }
}
```

### 문제점
* Text에 Emoji가 삽입되어 있는 경우 제대로 작동되지 않음  

***

### Example Code 2 (Example Code 1 문제 해결) 
```swift
func sizeOfString (string: String, constrainedToWidth width: Double) -> CGSize {
    let attributes = [NSFontAttributeName:self,]
    let attString = NSAttributedString(string: string,attributes: attributes)
    let framesetter = CTFramesetterCreateWithAttributedString(attString)
    return CTFramesetterSuggestFrameSizeWithConstraints(framesetter, CFRange(location: 0,length: 0), nil, CGSize(width: width, height: DBL_MAX), nil)
}
```