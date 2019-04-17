
在日期属性上增加`@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss.SSS")`即可。

pattern视返回格式而定。

示例：
```
@Setter
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class PayResult {

    /**
     * 支付状态 0 等待支付，1 支付成功
     */
    private int payStatus;

    /**
     * 支付成功时间
     */
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss.SSS")
    private Date payTime;

}
```
