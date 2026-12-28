<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o0q0_96ev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o0q0_96ev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:laptop-minimal-x" /></template>
