<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2-le-s-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d2-le-s-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-exclamation-point" /></template>
