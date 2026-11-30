<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rhlne65cf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rhlne65cf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:circle-dashed" /></template>
