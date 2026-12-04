<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hfrzivbny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":667,"height":108};
const content = `<path class="hfrzivbny"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:pixar" /></template>
