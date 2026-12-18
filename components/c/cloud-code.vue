<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ev8339bcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ev8339bcr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-code" /></template>
