<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/isq6h3bvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="isq6h3bvn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:postcard-gloss" /></template>
