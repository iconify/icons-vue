<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nqh9cvfbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="nqh9cvfbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:falco-wordmark" /></template>
