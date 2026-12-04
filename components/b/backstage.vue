<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzwcc_y7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="kzwcc_y7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:backstage" /></template>
