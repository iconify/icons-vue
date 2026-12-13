<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jzre11bxz.css';
import '../../css/r/r-uujmb0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="jzre11bxz"/><path class="r-uujmb0k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:svg" /></template>
