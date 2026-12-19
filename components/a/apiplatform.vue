<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cti094bbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="cti094bbr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:apiplatform" /></template>
