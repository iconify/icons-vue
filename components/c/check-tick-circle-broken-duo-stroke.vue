<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p09qbkggp.css';
import '../../css/q/qu7n0xkar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p09qbkggp"/><path class="qu7n0xkar"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-circle-broken-duo-stroke" /></template>
