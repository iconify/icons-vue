<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_m5w03_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y_m5w03_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-pass-through" /></template>
