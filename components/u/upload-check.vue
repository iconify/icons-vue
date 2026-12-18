<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2en24b4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2en24b4s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:upload-check" /></template>
