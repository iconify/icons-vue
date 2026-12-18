<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v9gkvzq9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v9gkvzq9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pill-plus" /></template>
