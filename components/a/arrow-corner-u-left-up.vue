<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tzvhk1bsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tzvhk1bsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-u-left-up" /></template>
