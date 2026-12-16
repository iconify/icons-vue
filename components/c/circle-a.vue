<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fp7v60b2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="fp7v60b2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:circle-a" /></template>
