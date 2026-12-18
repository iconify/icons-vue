<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-abol6jc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-abol6jc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-double-up" /></template>
