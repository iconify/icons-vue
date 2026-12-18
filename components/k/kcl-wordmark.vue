<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hjhp13j-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="hjhp13j-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:kcl-wordmark" /></template>
