<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dgjfx6mcs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dgjfx6mcs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:screw" /></template>
