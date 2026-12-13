<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qe9p7abfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="qe9p7abfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:oraclecloudintegrator" /></template>
