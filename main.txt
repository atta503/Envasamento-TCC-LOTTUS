#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define PUMP_IN1_GPIO 18      //pino que vai para o L298N
#define PUMP_IN2_GPIO 19      //pino que vai para o L298N
#define BUTTON_GPIO 23        //pino 4 ligado ao botão/sensor
#define PUMP_RUNTIME_MS 4000  //define tempo de acionamento da bomba (4seg)

static const char *TAG = "BOMBA_SENSOR"; //mensagem no ESP32

void app_main(void)
{
  ESP_LOGI(TAG, "Inicializando configuração..."  );      //mensagem de inicialização
  gpio_reset_pin(PUMP_IN1_GPIO); //Limpa qualquer configuração anterio, voltando ao estado de fábrica 
  gpio_set_direction(PUMP_IN1_GPIO, GPIO_MODE_OUTPUT); //configura o pino 18 como saída
  gpio_reset_pin(PUMP_IN2_GPIO); //Limpa qualquer configuração anterio, voltando ao estado de fábrica 
  gpio_set_direction(PUMP_IN2_GPIO, GPIO_MODE_OUTPUT); //configura o pino 19 como saída
  gpio_set_level(PUMP_IN1_GPIO, 0); //Nível lógico 0 (off)
  gpio_set_level(PUMP_IN2_GPIO, 0); //Nível lógico 0 (off)
  gpio_reset_pin(BUTTON_GPIO); //Limpa configurações do pino 4
  gpio_set_direction(BUTTON_GPIO, GPIO_MODE_OUTPUT); //configura o pino 4 como entrada
  gpio_set_pull_mode(BUTTON_GPIO, GPIO_PULLUP_ONLY);
  ESP_LOGI(TAG, "Sistema pronto. Aguardando acionamento do sensor no GPIO 4..."); //mensagem de sistema pronto

  while(1) {
    if (gpio_get_level(BUTTON_GPIO) == 0) { //Leitura do estado elétrico. Verifica se o sinal é igual 0, se for, então botão foi pressionado

      ESP_LOGI(TAG, "Sensor acionado! Ligando a bomba"); //mensagem de sensor acionado
      gpio_set_level(PUMP_IN1_GPIO, 1); //Envia 3,3V para o pino 18
      gpio_set_level(PUMP_IN2_GPIO, 0); //mantém 0V no pino 19

      vTaskDelay(pdMS_TO_TICKS(1000));
    }
    vTaskDelay(pdMS_TO_TICKS(50));
  }
}
