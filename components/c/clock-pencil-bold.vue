<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p3eup0bng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p3eup0bng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pencil-bold" /></template>
