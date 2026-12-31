<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u4xp8bcrg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="u4xp8bcrg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:recoil" /></template>
