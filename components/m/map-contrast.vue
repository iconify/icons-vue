<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i9592jbbr.css';
import '../../css/g/ghks1plth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i9592jbbr"/><path class="ghks1plth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-contrast" /></template>
