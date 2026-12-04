<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/phy_g38-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":2279.41,"height":353.7};
const content = `<path class="phy_g38-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:prada" /></template>
