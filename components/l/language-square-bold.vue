<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/red0rxbee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="red0rxbee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:language-square-bold" /></template>
