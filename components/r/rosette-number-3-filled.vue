<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ydvf7sbml.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ydvf7sbml"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-3-filled" /></template>
