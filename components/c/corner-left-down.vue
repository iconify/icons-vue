<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fh965sjux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fh965sjux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-left-down" /></template>
