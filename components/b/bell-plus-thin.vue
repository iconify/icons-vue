<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dyktd2-kb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="dyktd2-kb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bell-plus-thin" /></template>
