<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a1_jaobsv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a1_jaobsv primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:golang-duotone" /></template>
