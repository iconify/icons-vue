<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fxe7cwbob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fxe7cwbob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-3-columns" /></template>
