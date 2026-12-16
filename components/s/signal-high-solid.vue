<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mw-5knbce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mw-5knbce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-high-solid" /></template>
