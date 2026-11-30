<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrmxs7bzz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrmxs7bzz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:list-filter-plus-solid" /></template>
