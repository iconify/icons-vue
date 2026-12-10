<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hye2-pcpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="hye2-pcpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:xylophone" /></template>
