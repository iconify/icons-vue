<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e6w29xyll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6w29xyll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-pentagon" /></template>
