<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cerr7vegy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cerr7vegy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:truck-fast" /></template>
