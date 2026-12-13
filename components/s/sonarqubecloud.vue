<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w8bx-40kr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="w8bx-40kr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:sonarqubecloud" /></template>
