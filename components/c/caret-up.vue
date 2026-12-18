<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iq5k6u9li.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iq5k6u9li"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:caret-up" /></template>
