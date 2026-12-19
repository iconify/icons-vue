<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vg9od6bnx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vg9od6bnx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:glass" /></template>
