<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/es047qbyo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="es047qbyo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-down-corner" /></template>
