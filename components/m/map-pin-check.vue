<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wh93yjr-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wh93yjr-e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-check" /></template>
