<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wuxv7jjeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wuxv7jjeb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:caret-down" /></template>
