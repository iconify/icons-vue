<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dnem_mb_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dnem_mb_p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bread" /></template>
