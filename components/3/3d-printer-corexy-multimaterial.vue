<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmvowybyr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wmvowybyr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:3d-printer-corexy-multimaterial" /></template>
