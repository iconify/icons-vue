<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k5y_holpr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":102.6,"height":144};
const content = `<path clip-rule="evenodd" class="k5y_holpr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:typesafe-ai-dark" /></template>
