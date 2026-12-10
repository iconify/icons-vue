<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s35n0tb9q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="s35n0tb9q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:hourglass-slash-light" /></template>
