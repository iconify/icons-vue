<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pv9llf8gj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pv9llf8gj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bell-settings" /></template>
