<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uckbsy6sx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uckbsy6sx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-arrow-left" /></template>
