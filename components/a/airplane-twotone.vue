<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/svhlxn78f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="svhlxn78f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:airplane-twotone" /></template>
