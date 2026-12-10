<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/om83lcbzn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="om83lcbzn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:guitar-electric-thin" /></template>
