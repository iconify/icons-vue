<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nvulylmgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="nvulylmgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:hourglass-slash" /></template>
