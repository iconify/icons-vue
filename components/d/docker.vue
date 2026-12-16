<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gdq2i_--g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":1251.74,"height":754.67};
const content = `<path class="gdq2i_--g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:docker" /></template>
