<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/psi737zew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="psi737zew"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:troubleshoot" /></template>
