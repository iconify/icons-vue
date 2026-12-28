<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bm6_e_bxc.css';
import '../../css/d/dyag8u0fr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="bm6_e_bxc"/><path class="dyag8u0fr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:apachesolr-wordmark" /></template>
