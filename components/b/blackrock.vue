<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g4w1-cc-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":152,"height":22};
const content = `<path class="g4w1-cc-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:blackrock" /></template>
