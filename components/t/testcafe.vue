<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqvl_fi6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="gqvl_fi6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:testcafe" /></template>
