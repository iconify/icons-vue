<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vb-043boz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vb-043boz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:grid-columns" /></template>
