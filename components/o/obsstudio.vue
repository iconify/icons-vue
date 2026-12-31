<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ljru150se.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ljru150se"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:obsstudio" /></template>
