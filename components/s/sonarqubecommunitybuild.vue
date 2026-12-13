<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ym9bsrzos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ym9bsrzos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:sonarqubecommunitybuild" /></template>
