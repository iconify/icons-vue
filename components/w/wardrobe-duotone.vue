<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/c/ckug9kbjn.css';
import '../../css/v/v89pbbbak.css';
import '../../css/w/w3cjkmbfr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ckug9kbjn"/><path class="v89pbbbak"/><path class="w3cjkmbfr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:wardrobe-duotone" /></template>
