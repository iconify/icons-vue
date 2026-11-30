<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bwd07qb-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bwd07qb-q primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:brain-off-duotone" /></template>
