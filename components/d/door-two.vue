<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sef4s13kt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sef4s13kt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:door-two" /></template>
