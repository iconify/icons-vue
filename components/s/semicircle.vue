<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0m85nbjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0m85nbjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:semicircle" /></template>
