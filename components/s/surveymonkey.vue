<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xo3d5lbfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="xo3d5lbfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:surveymonkey" /></template>
