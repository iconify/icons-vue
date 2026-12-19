<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfo27w2ai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfo27w2ai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-more" /></template>
