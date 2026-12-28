<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z82h_106f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="z82h_106f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:discordpy" /></template>
