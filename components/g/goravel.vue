<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sy9bjfbhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="sy9bjfbhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:goravel" /></template>
