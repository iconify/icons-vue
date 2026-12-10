<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cn2eeqblt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cn2eeqblt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:hourglass-slash-bold" /></template>
