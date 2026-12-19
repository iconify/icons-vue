<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fxkewxfek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fxkewxfek"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-fold-2" /></template>
