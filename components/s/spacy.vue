<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yd81rqbsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="yd81rqbsj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:spacy" /></template>
