<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2717uv7r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2717uv7r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:piechart-01" /></template>
