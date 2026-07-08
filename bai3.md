# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Robustness & Maintainability)

## Câu hỏi

(Bản gốc do người dùng cung cấp)

## Trả lời

## 1. Phân tích lỗ hổng

-   Không kiểm tra tài khoản có tồn tại hay không, dễ phát sinh
    NullPointerException.
-   Không kiểm tra số tiền chuyển phải lớn hơn 0.
-   Không kiểm tra tài khoản nguồn có đủ số dư.
-   Không xử lý trường hợp chuyển cho chính mình.
-   Không bắt và xử lý Exception phù hợp.
-   Không sử dụng Transaction, có thể cập nhật một tài khoản thành công
    nhưng tài khoản còn lại thất bại.
-   Không ghi log phục vụ kiểm tra và truy vết.
-   Sử dụng kiểu double cho tiền tệ có thể gây sai số, nên dùng
    BigDecimal.

## 2. Chuỗi Prompt cải tiến

### Vòng 1 - Robustness

``` text
Đóng vai trò Senior Java Developer. Cải tiến hàm transfer bằng cách kiểm tra null, số tiền > 0, đủ số dư và ném các Custom Exception phù hợp. Chỉ sau khi vượt qua tất cả validation mới thực hiện chuyển tiền.
```

### Vòng 2 - Maintainability

``` text
Tiếp tục cải tiến mã nguồn trên. Sử dụng Spring Boot @Transactional để đảm bảo tính Atomicity. Tích hợp Lombok @Slf4j để ghi log trước, sau và khi xảy ra lỗi. Tuân thủ Clean Code.
```

### Vòng 3 - Context-specific Tuning

``` text
Tiếp tục cải tiến. Trả về TransactionResult thay vì void. Viết JUnit Test kiểm thử trường hợp chuyển tiền thất bại do không đủ số dư bằng Mockito.
```

## 3. Mã nguồn Java

``` java
@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(Long fromId, Long toId, BigDecimal amount) {

        if (amount.compareTo(BigDecimal.ZERO) <= 0)
            throw new InvalidAmountException();

        Account from = accountRepository.findById(fromId)
                .orElseThrow(AccountNotFoundException::new);

        Account to = accountRepository.findById(toId)
                .orElseThrow(AccountNotFoundException::new);

        if (from.getBalance().compareTo(amount) < 0)
            throw new InsufficientBalanceException();

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        accountRepository.save(from);
        accountRepository.save(to);

        log.info("Transfer {} from {} to {}", amount, fromId, toId);

        return new TransactionResult(true, "SUCCESS");
    }
}
```

## 4. JUnit Test

``` java
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    AccountRepository repository;

    @InjectMocks
    AccountService service;

    @Test
    void shouldThrowWhenBalanceNotEnough() {

        Account account = new Account();
        account.setBalance(new BigDecimal("100"));

        when(repository.findById(1L)).thenReturn(Optional.of(account));
        when(repository.findById(2L)).thenReturn(Optional.of(new Account()));

        assertThrows(
            InsufficientBalanceException.class,
            () -> service.transfer(
                1L,
                2L,
                new BigDecimal("200"))
        );
    }
}
```
