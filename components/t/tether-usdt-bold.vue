<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ha28jebhe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ha28jebhe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tether-usdt-bold" /></template>
