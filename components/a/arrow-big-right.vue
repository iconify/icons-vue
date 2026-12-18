<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w04frwmve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w04frwmve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-big-right" /></template>
