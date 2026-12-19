<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y7776tbtz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="y7776tbtz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:thanos" /></template>
