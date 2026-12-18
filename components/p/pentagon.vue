<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dodr58btx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dodr58btx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pentagon" /></template>
