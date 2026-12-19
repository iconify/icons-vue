<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ywjr4vhzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ywjr4vhzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-timeline" /></template>
