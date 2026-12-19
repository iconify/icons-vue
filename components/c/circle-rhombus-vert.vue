<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jmpby3bah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jmpby3bah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-rhombus-vert" /></template>
