<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yo5biqb0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="yo5biqb0q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:aurelia" /></template>
