<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ctjjkpb9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ctjjkpb9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:command" /></template>
