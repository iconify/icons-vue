<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_g64xb6l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="y_g64xb6l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:star-in-circle" /></template>
