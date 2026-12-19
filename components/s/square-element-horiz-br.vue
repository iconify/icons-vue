<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o92uulbrk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o92uulbrk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-horiz-br" /></template>
