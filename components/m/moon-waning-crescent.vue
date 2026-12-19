<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fl__8abxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fl__8abxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-waning-crescent" /></template>
