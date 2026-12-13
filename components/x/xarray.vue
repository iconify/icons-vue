<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s7wtx0w4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="s7wtx0w4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:xarray" /></template>
