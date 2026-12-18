<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aw13_6x2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aw13_6x2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone" /></template>
