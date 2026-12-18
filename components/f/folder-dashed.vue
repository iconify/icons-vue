<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zbva9k2cv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zbva9k2cv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:folder-dashed" /></template>
