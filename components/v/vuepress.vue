<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bfc9jm1pj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="bfc9jm1pj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:vuepress" /></template>
