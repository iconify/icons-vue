<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zl9wo2nyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zl9wo2nyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-left" /></template>
