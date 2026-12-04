<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bi8ekvb8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":98.9,"height":144};
const content = `<path clip-rule="evenodd" class="bi8ekvb8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:typesafe-ai-light" /></template>
