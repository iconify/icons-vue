<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vlh1-vb1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vlh1-vb1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:kyverno" /></template>
