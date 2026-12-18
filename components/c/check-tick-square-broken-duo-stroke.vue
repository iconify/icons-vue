<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lsov6efze.css';
import '../../css/q/qu7n0xkar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lsov6efze"/><path class="qu7n0xkar"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-broken-duo-stroke" /></template>
