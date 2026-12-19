<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzrlt3rgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kzrlt3rgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-arrow-down" /></template>
