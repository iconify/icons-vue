<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w0kf-vbmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w0kf-vbmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:columns-2-plus-right" /></template>
