# RoomBook — Reserva de Salas

API REST para reserva de salas de reunião com validação automática de conflito de horário.

## O que o sistema faz

O RoomBook gerencia salas de reunião de um escritório. Você cadastra as salas e faz reservas com data e horário. O sistema verifica automaticamente se já existe uma reserva no mesmo horário e impede o conflito.

**Exemplo de uso:**

```
POST /rooms                 → Cadastra a sala "Sala 01 - 10 lugares"
POST /bookings              → Reserva a Sala 01 das 14h às 15h no dia 10/07
POST /bookings              → Tenta reservar a Sala 01 das 14h30 às 15h30 → 409 Conflict
GET  /bookings/today/1      → Lista todas as reservas de hoje da Sala 01
```

## Tecnologias

- Java 17
- Spring Boot
- Spring Data JPA
- MySQL
- Bean Validation

## Entidades

### Room
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| name | String | @NotBlank |
| capacity | Integer | @Positive |
| location | String | Descrição do local (ex: "2º andar") |

### Booking
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| room | Room | @ManyToOne |
| date | LocalDate | @NotNull, @FutureOrPresent |
| startTime | LocalTime | @NotNull |
| endTime | LocalTime | @NotNull (deve ser depois de startTime) |
| bookedBy | String | @NotBlank (nome de quem reservou) |

## Endpoints

| Método | Rota | O que faz |
|--------|------|-----------|
| POST | `/rooms` | Cadastra uma sala |
| GET | `/rooms` | Lista todas as salas |
| POST | `/bookings` | Cria uma reserva (valida conflito) |
| GET | `/bookings?roomId=&date=` | Lista reservas filtradas |
| GET | `/bookings/today/{roomId}` | Reservas de hoje de uma sala |
| DELETE | `/bookings/{id}` | Cancela uma reserva |

## Lógica de conflito

Antes de salvar uma reserva, o service roda uma query que verifica:

```sql
SELECT COUNT(*) FROM booking
WHERE room_id = :roomId
AND date = :date
AND start_time < :endTime
AND end_time > :startTime
```

Se retornar > 0, já tem alguém nesse horário. O sistema retorna **409 Conflict** com a mensagem dizendo qual horário tá ocupado.

## Estrutura do projeto

```
src/main/java/com/marcus/roombook/
├── controller/
│   ├── RoomController.java
│   └── BookingController.java
├── model/
│   ├── Room.java
│   └── Booking.java
├── repository/
│   ├── RoomRepository.java
│   └── BookingRepository.java
├── service/
│   └── BookingService.java
├── dto/
│   └── BookingRequest.java
├── exception/
│   └── BookingConflictException.java
└── RoombookApplication.java
```

## O que eu aprendo com esse projeto

- Validação de regra de negócio no service (conflito de horário)
- Query JPQL customizada com múltiplas condições
- Tratamento de exceção customizada (BookingConflictException → 409)
- Trabalhar com LocalDate e LocalTime
- Validação customizada (endTime > startTime)
- @ExceptionHandler para respostas de erro formatadas

## Como rodar

```bash
# Clone o repo
git clone https://github.com/marcus655/roombook.git
cd roombook

# Configure o banco no application.properties
# spring.datasource.url=jdbc:mysql://localhost:3306/roombook
# spring.datasource.username=root
# spring.datasource.password=sua_senha

# Rode
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`.

## Status

🔵 Planejado
