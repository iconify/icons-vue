<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p8q1vj79p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p8q1vj79p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-left" /></template>
