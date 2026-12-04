<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d473f_9dh.css';
import '../../css/l/l30y2dwie.css';
import '../../css/m/m8k2b1bdv.css';
import '../../css/f/f3ge4ygly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":86,"height":86,"left":7,"top":7};
const content = `<rect class="d473f_9dh"/><path class="l30y2dwie"/><circle class="m8k2b1bdv"/><circle class="f3ge4ygly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:tapetide-light" /></template>
