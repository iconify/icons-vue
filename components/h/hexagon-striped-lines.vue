<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h105b9bei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h105b9bei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-striped-lines" /></template>
