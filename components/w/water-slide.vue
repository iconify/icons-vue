<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7zrnh0hd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7zrnh0hd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:water-slide" /></template>
