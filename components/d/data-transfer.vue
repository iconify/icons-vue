<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xuj4s9hhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xuj4s9hhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:data-transfer" /></template>
