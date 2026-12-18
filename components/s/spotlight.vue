<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5xjiqb4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5xjiqb4b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:spotlight" /></template>
