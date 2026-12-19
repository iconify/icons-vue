<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3ne1x7-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x3ne1x7-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bold" /></template>
