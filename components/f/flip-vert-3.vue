<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d9oc9xtxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d9oc9xtxt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flip-vert-3" /></template>
