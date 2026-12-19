<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kc39sbccs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kc39sbccs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-corner-sparkles" /></template>
