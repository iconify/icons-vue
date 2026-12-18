<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zwgm56dgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zwgm56dgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:volume-limit" /></template>
