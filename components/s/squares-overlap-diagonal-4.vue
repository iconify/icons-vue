<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-rhdx_ej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-rhdx_ej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:squares-overlap-diagonal-4" /></template>
