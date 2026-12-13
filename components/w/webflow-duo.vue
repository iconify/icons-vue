<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jwvjl17nz.css';
import '../../css/j/j7auhjbxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jwvjl17nz secondary"/><path class="j7auhjbxg primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:webflow-duo" /></template>
