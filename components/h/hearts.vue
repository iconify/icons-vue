<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-ussx9em.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e-ussx9em"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hearts" /></template>
