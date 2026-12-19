<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfxs18baq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfxs18baq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:boolean-trim" /></template>
