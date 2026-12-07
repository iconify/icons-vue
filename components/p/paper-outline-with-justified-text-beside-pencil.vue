<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wt6p-jcez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="wt6p-jcez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:paper-outline-with-justified-text-beside-pencil" /></template>
