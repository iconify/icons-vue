<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/on4-ohbjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="on4-ohbjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-yen" /></template>
