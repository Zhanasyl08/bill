<template>
  <section class="main">
    <div class="main_body">
      <div class="main_body__carts">
        <div class="main_body__carts_img"></div>
        <div class="main_body__carts_name"></div>
        <div class="main_body__carts_price"></div>
      </div>
      <div class="main_body__buyer">
        <div class="main_body__buyer_sell"><button></button></div>
        <div class="main_body__buyer_counter"></div>
        <div class="main_body__buyer__buy"><button></button></div>
      </div>
    </div>

    <div class="main_receipt">
      <div class="main_receipt__title"></div>
      <div class="main_recepit__items">
        <div class="main_recepit__items_name"></div>
        <div class="main_receipt__items_count"></div>
        <div class="main_recepit__items_price"></div>
      </div>
      <div class="main_receipt__output">
        <div class="main_receipt__output_total"></div>
        <div class="main_receipt__output_price"></div>
      </div>
    </div>
  </section>
</template>
<script setup>
import App from "../App.vue";

App;
</script>
