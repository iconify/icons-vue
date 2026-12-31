<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iivvo32_r.css';
import '../../css/c/ca9mqx36y.css';
import '../../css/z/z3cl58fdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="iivvo32_r"/><path class="ca9mqx36y"/><path class="z3cl58fdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:hack" /></template>
