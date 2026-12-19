<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/es-on3ibn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="es-on3ibn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:car-door-glass-down-2" /></template>
