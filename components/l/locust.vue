<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mxw674btu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="mxw674btu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:locust" /></template>
