<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ox4aiibey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ox4aiibey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:pestphp" /></template>
