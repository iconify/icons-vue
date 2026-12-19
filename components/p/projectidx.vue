<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ef_hi4bnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ef_hi4bnl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:projectidx" /></template>
