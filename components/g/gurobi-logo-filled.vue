<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a49bcw2uz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a49bcw2uz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gurobi-logo-filled" /></template>
