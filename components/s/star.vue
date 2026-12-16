<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akiigub6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="akiigub6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:star" /></template>
