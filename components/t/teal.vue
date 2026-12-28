<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vjm3-21js.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vjm3-21js"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:teal" /></template>
