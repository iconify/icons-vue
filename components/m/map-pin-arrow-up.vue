<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xec6hub0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xec6hub0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-arrow-up" /></template>
