<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yilsdo17d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":298,"height":56.4};
const content = `<path class="yilsdo17d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:casio" /></template>
