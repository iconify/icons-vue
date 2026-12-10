<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/px6j9gbte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="px6j9gbte"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-pencil-bold" /></template>
