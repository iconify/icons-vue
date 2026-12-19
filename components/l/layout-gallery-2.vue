<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rv5cq4ywi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rv5cq4ywi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-gallery-2" /></template>
