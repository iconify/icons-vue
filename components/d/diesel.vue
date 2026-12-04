<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uy8z9z-fz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uy8z9z-fz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:diesel" /></template>
