<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ti8myindd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ti8myindd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:goravel-wordmark" /></template>
